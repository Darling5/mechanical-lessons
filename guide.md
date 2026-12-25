# 尺寸都合格，装配还是卡住

先固定样件、工况和测试方法，每次只改变一个条件。下表给出排查方向，根因要靠对照确认。

| 观察到的情况 | 下一步检查 | 如何对照 |
| --- | --- | --- |
| 只在某个方向卡住 | 核对基准方向、拔模斜度和定位重复约束 | 对比入口、底部和转角截面 |
| 有些组合能装，有些不能 | 记录每个样件在同一截面的实测值 | 交叉换件，查看问题跟随哪一件 |
| 锁紧前顺畅，锁紧后卡住 | 标记支承面、间距和锁付顺序 | 在同一基准下量锁紧前后的变形 |
| 位置够，工具却进不去 | 将工具的进入、旋转和退出包络叠到装配图 | 用实际工装演示一次装配和拆卸 |

## 装配间隙极限估算

20.00 ±0.15 mm 的腔体装入 19.80 ±0.10 mm 的零件，名义间隙 0.20 mm，极限总间隙为 −0.05 至 0.45 mm。

一维刚性配合，两尺寸采用对称公差。最小总间隙为最小净宽减最大零件宽，最大值反向组合。未考虑偏心、形位、翘曲、温度和夹紧变形，不能直接推出单边间隙。

[下载离线计算器](https://github.com/Darling5/mechanical-lessons/raw/refs/heads/main/calculator.html) · [查看公式与资料](https://github.com/Darling5/mechanical-lessons/blob/main/calculator.html)

## 如何判断有改善

保留配对编号，记录实测间隙、接触印迹和装拆顺序。实物试装、受力和模具刀路分开验证。

可把下表复制到本地，公开讨论前请先脱敏。

| 工况与样本量 | 原始值 | 唯一改动 | 复测值 | 仍不适用的条件 |
| --- | --- | --- | --- | --- |
| | | | | |

参考资料　[PTC 一维极限公差分析](https://support.ptc.com/help/creo/creo_pma/r12/usascii/model_analysis/eztol/types_of_tol_stackup.html)

[返回首页](README.md) · [向同行求助](https://github.com/Darling5/mechanical-lessons/issues/new?template=help.yml)
