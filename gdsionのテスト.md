SiONというMMLパーサ＆ソフトシンセ(chiptune, FM音源とか)をgodotに移植したもの

https://github.com/YuriSizov/gdsion

MMLの文法はこちら
https://keim.github.io/SiON/mmlref/sion_mml_reference.html

サンプルプロジェクト
[test_gdsion.zip](https://github.com/user-attachments/files/21255729/test_gdsion.zip)

MMLサンプル

`// Final Fantsy opening`
`t76 `
`// tr1 main melody`
`%1 $ @2 v12 o6 l8 q6 @lfo10 ma0,10,10,30`
`[cfgcb-4ag fe16f16gff4e4 dgad<c4>b-a gf+16a16gda4g4] `
`< d2c4.>a b-.a16gf+ gab-<c e-2d4.>b-< cc16d-16cc16d-16c>b-ag;`

`// tr2 sub melody`
`%1 $ @2 v8 o5 l8 q6 @lfo10 ma0,10,10,30`
`[c4.c16d16fdeg de16f16gg16a16b-4g4 g4f+g16a16b-gf<c>b-4b4<c4>b-4] `
`l16 b-aga b-8e8 agfga8f8 l8 ge-dc d4fa << c4>a-4b-4g4 c4>l16fga-fg4e4;`

`// tr3 bass`
`%1 $ @8 v16 o4 l4 q7`
`[fedc>b-b<c2 b-agfgfec] `
`b-2f2e-4d4g4f4 a-4e-4d4g4 a-4<d-4c4>b- ;`