# vxe-grid学习避坑指南

#### 1.vxe-grid columns子项的editRender.events.change事件无法实时获取到当前行的属性值(即使是失去焦点后也不取不到实际值的改变) 只需在editRender内部添加属性immediate属性为true即开启状态  此属性默认是false的



