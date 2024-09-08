### Json格式
{}：根标签<br>
&emsp;|_ {} id：套装id<br>
&emsp;&emsp;|_ {}<br>
&emsp;&emsp;&emsp;|_ {} name：套装名<br>
&emsp;&emsp;&emsp;&emsp;|_ {} "effects"：可选，药水效果组<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;|_ {}<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ {} effect：药水效果命名空间id<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;&emsp;|_ "level"：药水效果等级<br>
&emsp;&emsp;&emsp;&emsp;|_ {} "attrGethers"：属性词条组<br>
&emsp;&emsp;&emsp;&emsp;&emsp;|_ {}：一个或多个属性词条<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ {} EntryId：属性词条id<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "autoUUID"<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ [] "OnlyItems"：可选<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;|_ []：一个或多个物品<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ item：物品命名空间id<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ [] "OnlySlots" <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;|_ [] <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ slot<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "value"<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "uuid"：可选，uuid<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "modifierName"<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "operation"<br>