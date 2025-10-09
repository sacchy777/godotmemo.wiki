just for test. sftp server (paramiko) sample
import os
import socket
import threading
import time
import paramiko
from paramiko import SFTPServerInterface, SFTPAttributes, SFTPHandle, SFTPServer
import io

# 鍵の生成（初回のみ）
host_key = paramiko.RSAKey.generate(2048)
host_key.write_private_key_file("server_rsa.key")

class LoggingFileWrapper(io.IOBase):
    def __init__(self, fileobj):
        self.fileobj = fileobj

    def write(self, data):
        print(f"[LoggingFileWrapper] write called with: {data!r}")
        return self.fileobj.write(data)

    def flush(self):
        print("[LoggingFileWrapper] flush called")
        return self.fileobj.flush()

    def close(self):
        print("[LoggingFileWrapper] close called")
        return self.fileobj.close()

    def fileno(self):
        return self.fileobj.fileno()
    
    def writable(self):
        return True  
    
    def seek(self, offset, whence=0):
        print(f"[LoggingFileWrapper] seek called with offset={offset}, whence={whence}")
        return self.fileobj.seek(offset, whence)
    
    def __getattr__(self, name):
        return getattr(self.fileobj, name)



class WritableHandle(SFTPHandle):
    def __init__(self, fileobj, flags):
        super().__init__()
        self.flags = flags
        self.fileobj = LoggingFileWrapper(fileobj)
        self.readable = bool(flags & os.O_RDONLY or flags & os.O_RDWR)
        self.writable = bool(flags & os.O_WRONLY or flags & os.O_RDWR)
        self.filename = None
        self.readfile = self.fileobj if self.readable else None
        # writefile を設定しないことで write() を使わせる
        print(f"Has writefile: {hasattr(self, 'writefile')}, value: {getattr(self, 'writefile', 'N/A')}")

    def write(self, offset, data):
        print(f"[WritableHandle.write] offset={offset}, data={data!r}")
        try:
            self.fileobj.seek(offset)
            self.fileobj.write(data)
            self.fileobj.flush()
            return paramiko.SFTP_OK
        except Exception as e:
            print(f"[WritableHandle.write] Error: {e}")
            return paramiko.SFTPServer.convert_errno(getattr(e, 'errno', 1))


    def close(self):
        try:
            self.fileobj.flush()
            self.fileobj.close()
            print("File closed successfully")
            return paramiko.SFTP_OK
        except Exception as e:
            print(f"Error closing file: {e}")
            return paramiko.SFTPServer.convert_errno(getattr(e, 'errno', 1))
        
# ユーザー認証
class StubServer(paramiko.ServerInterface):
    def check_auth_password(self, username, password):
        print(f"Received username: {username}, password: {password}")
        if username == "testuser" and password == "testpass":
            return paramiko.AUTH_SUCCESSFUL
        return paramiko.AUTH_FAILED

    def get_allowed_auths(self, username):
        return "password"

    def check_channel_request(self, kind, chanid):
        if kind == "session":
            return paramiko.OPEN_SUCCEEDED
        return paramiko.OPEN_FAILED_ADMINISTRATIVELY_PROHIBITED

ROOT_DIR = os.getcwd()  # サーバ起動時のディレクトリをルートとする
class StubSFTPServer(SFTPServerInterface):
    def __init__(self, server):
        super().__init__(server)

    def _realpath(self, path):
        # SFTPクライアントからのパスをローカルの絶対パスに変換
        safe_path = os.path.normpath(path).lstrip(os.sep)
        return os.path.join(ROOT_DIR, safe_path)

    def list_folder(self, path):
        real_path = self._realpath(path)
        attrs = []
        for filename in os.listdir(real_path):
            attr = SFTPAttributes.from_stat(os.stat(os.path.join(real_path, filename)))
            attr.filename = filename
            attrs.append(attr)
        return attrs

    def open(self, path, flags, attr):
        real_path = self._realpath(path)
        print(f"Opening file: {real_path} with flags: {flags}")

        mode = 'rb'
        if flags & os.O_WRONLY:
            mode = 'wb'
        elif flags & os.O_RDWR:
            mode = 'r+b'
        elif flags & os.O_APPEND:
            mode = 'ab'

        try:
            f = open(real_path, mode)
            handle = WritableHandle(f, flags)
            print(f"Returning handle: {handle}, writable: {handle.writable}, has write: {hasattr(handle, 'write')}, callable: {callable(handle.write)}")
            handle.filename = real_path
            return handle
        except OSError as e:
            print(f"Failed to open file: {e}")
            return paramiko.SFTPServer.convert_errno(e.errno)


# サーバ起動
def start_sftp_server():
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.bind(("localhost", 2222))
    sock.listen(100)
    print("SFTP server listening on port 2222...")

    while True:
        client, addr = sock.accept()
        transport = paramiko.Transport(client)
        transport.add_server_key(host_key)

        server = StubServer()
        transport.start_server(server=server)
        # SFTP subsystem handler を登録
        transport.set_subsystem_handler(
            'sftp',
            paramiko.SFTPServer,
            lambda channel: StubSFTPServer(server)
        )

        channel = transport.accept(20)
        if channel is None:
            continue

        print(f"Accepted channel: {channel.get_name()}")
        while transport.is_active():
            time.sleep(1)




# スレッドで起動
threading.Thread(target=start_sftp_server).start()
