v3版本独享
```java
    new CircleDialog.Builder(this)
             //anchorView参照view，triangleGravity三角的位置
            .setPopup(anchorView, triangleGravity)
            .setPopupItems(items, OnRvItemClickListener)//Arrays或List
            .setPopupItems(items, layoutManager, OnRvItemClickListener)
            .setPopupItems(Adapter, layoutManager)
            .setPopupItems(Adapter, layoutManager, ItemDecoration)
            .setPopupTriangleShow(show)//是否显示三角
            .setPopupTriangleSize(width, height)//设置三角的大小
            .configPopup(ConfigPopup)//配置列表更多的属性
            .show();
```