# 原始资料索引

本仓库仅保存自行整理的学习笔记、推导及必要的工程参数；不复制整份第三方报告、计算书、截图或课程全文。原始资料留在用户本地或 ChatGPT 项目附件内，需要核查时重新提供/读取。

|资料|用途与定位|
|---|---|
|LPD04810数字控制AC-DC变换器（PFC-LLC）硬件设计报告.docx|文七电源，Rev1.0，2021-08-17；§1整机，§2 PFC原理，§3 LLC原理/FHA（目录13–20页），§4 PFC设计，§5 LLC设计，§6原理图与控制|
|LLC主功率计算书.xmcd|原始 Mathcad 工作表；1.规格/变比/增益/谐振/电流；2.变压器；3.谐振电感；4.MOS；5.整流；6.输出电容|
|PFC主功率计算书.xmcd|原始 Mathcad 工作表；规格、整流桥、电感、二极管、MOS、母线电容、EMI与保护|
|LLC-01～06 课程口播、AI摘要、思维导图|原项目会话资料；转写可能错误，优先结合原图、报告及独立计算核查|
|Model 7–11|课程演示编号，原始Simulink工程文件未获得|
|STW24NM60N 等数据手册|LLC-14 已核对下列 ST/Vishay 手册，仍需验证实际工况和采购版本|

## 计算书版本识别

- LLC主功率计算书.xmcd SHA-256：78dd68f6774747da5c757a6bc0802f120e5af7073ffb5d77a57bcf373a1610bc
- PFC主功率计算书.xmcd SHA-256：abf45c4545b7e2c55d694536ce9faa1badc3f468b96a4845435b2a232b9611f6

本版通过 XML 查看定义、保存结果和部分具体公式；未运行 Mathcad。早期课程原图和口播未全部逐帧复查。PFC 课程顺序需用户后续提供资料确认。

## V1.3 厂商资料核查（与课程原始资料区分）

- [TDK Mn-Zn Ferrite 材料特性手册，2026-04-20](https://product.tdk.com/en/system/files/dam/doc/product/ferrite/ferrite/ferrite-core/catalog/ferrite_material_characteristics_en.pdf)：第3、6页磁材总览与温度曲线，按相同测试条件比较，已核对页面图表。
- [TDK B3264*H 谐振薄膜电容数据手册，2026-06](https://product.tdk.com/system/files/dam/doc/product/capacitor/film/mkp_mfp/data_sheet/20/20/ds/mmkp_b32641h_b32643h.pdf)：参考选型字段，不是项目法拉料号；文本已读，部分页面图像未加载。
- [New England Wire Technologies Litz Wire brochure](https://newenglandwire.com/wp-content/uploads/2017/12/NE-Wire-Litz-Wire-Brochure-2024.pdf)：第2页利兹线构造及高频用途，已核对页面图像。

参见 [LLC-09](../docs/llc/09-transformer-design-1.md)。项目确切磁材/骨架规格、法拉电容订货型号与线材绝缘认证仍待取得；不上传厂商原件。

## V1.7 绕制与打样

- LLC-12 用户提供的完整口播和摘要截图：讲师绕制规格与原书有180/200股差异，原始变压器绕制规格书、骨架/理线图和PCB未获。
- 已核对硬件设计报告Rev1.0 §5.3、§6.2.1图6.8相关内容；TA1主变、LA3谐振电感，当前图像分辨率不足以核对针脚与极性。
- [IEC 60085:2004 热分类表公开预览](https://standards.theiteh.com/catalog/standards/iec/4bf9e47a-9ec6-4a56-a033-5f2011b1a319/iec-60085-2004)：仅用于核实传统F=155°C、H=180°C对应数值，不确定本产品适用标准版本及整机绝缘要求。

## V1.9 半导体与输出电容厂商资料

- [ST STW24NM60N DocID18047 Rev4，2014-07](https://www.st.com/resource/en/datasheet/stw24nm60n.pdf)：第1、3～5页文字核对；本轮截图接口加载失败。
- [Vishay VS-MUR3020WT-N3 Doc94080，2018-10-09](https://www.vishay.com/docs/94080/vs-mur3020wt-n3.pdf)：第1页文字、额定值及共阴极封装图核对；恢复参数需按实际条件进一步核实。
- [Panasonic EEUFR1J471 FR-A规格页](https://industrial.panasonic.com/ww/products/pt/aluminum-cap-lead/models/EEUFR1J471)；[北美规格页](https://na.industrial.panasonic.com/products/capacitors/aluminum-electrolytic-capacitors/radial-lead-type/series/83367/model/83797)：470 μF/63 V厂商参考示例，非项目实际采购型号。详细曲线与真实料号待取得。
- 参见 [LLC-14](../docs/llc/14-semiconductor-selection.md)、[LLC-15](../docs/llc/15-output-capacitor-design.md)。不上传原始第三方手册。
