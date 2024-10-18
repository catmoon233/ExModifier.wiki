# Json格式
{}：根标签<br>
&emsp;|_ "type"：类型，可选项：
~~~
"ALL","UNKNOWN","ATTACKABLE","ARMOR","WEAPON",
"HELMET","CHESTPLATE","LEGGINGS","BOOTS","RANGED","MISC",
"FISHING_ROD","TRIDENT","CROSSBOW","BOW",
"SHIELD","PICKAXE","AXE","SHOVEL","HOE","SWORD","TRINKET",
"HAND","OFFHAND","MAINHAND","OFFHAND_HAND"
~~~
&emsp;|_ {} id：套装id，套装id要与对应词条id一样才会生效<br>
&emsp;&emsp;|_ {} 不同件套时生效<br>
&emsp;&emsp;&emsp;|_ {} SuitNumber：身上有 本项 件套时生效，使用整数，范围1～4<br>
&emsp;&emsp;&emsp;&emsp;|_ "trigger"：可选，触发器，可选项：`"tick","on_hurt","attack"`<br>
&emsp;&emsp;&emsp;&emsp;|_ {} "effects"：可选，药水效果组<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;|_ {}：一个或多个药水效果<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ {} effect：药水效果命名空间id<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;&emsp;|_ "level"：药水效果等级<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;&emsp;|_ "time"：药水效果持续时间，以tick为单位，默认20<br>
&emsp;&emsp;&emsp;&emsp;|_ [] "commands"：可选，命令组，每tick执行一次<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;|_ []：一条或多条命令<br>
&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ command：命令<br>
&emsp;&emsp;&emsp;&emsp;|_ {} "attrGethers"：属性组<br>
&emsp;&emsp;&emsp;&emsp;&emsp;|_ {}：一个或多个属性<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ {} AttributeId：属性命名空间id<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "autoUUID"：可选，"uuid"为空时为true，本项根据"modifierName"生成uuid<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "isRandom"：可选，是否随机值<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "minValue"：可选，随机最小值<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "maxValue"：可选，随机最大值<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ [] "mayValues"：可能值组<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ []：一个或多个可能值<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ mayValue：可能值<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ [] "OnlyItems"：可选，表示本词条仅在所包含物品上生效<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;|_ []：一个或多个物品<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ item：物品命名空间id<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ [] "OnlySlots" <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;|_ [] <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|&emsp;&emsp;|_ slot<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "value"：属性值<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "uuid"：可选，uuid<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "modifierName"：可选，属性名，"uuid"为空时建议本项为空，避免uuid重复<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|_ "operation"：属性操作符，可选项有:
~~~
"add","multiply","multiply_base","multiply_total", 
"mainhand","offhand","head","chest","legs","feet"
~~~
# 示例
~~~
{
  "type": "ALL",
  "Example": {
    "1": {
      "effect": {
        "apotheosis:knowledge": {
          "level": 1
        }
      },
      "attrGethers": {
         "minecraft:generic.max_health": {
          "autoUUID": true,
          "OnlyItems": [
            "minecraft:iron_sword"
          ],
          "OnlySlots": [
            "mainhand"
          ],
          "value": 10,
          "uuid": "1103e4567-e89b-110d3-a456-41066141740010",
          "modifierName": "Example",
          "operation": "add"
        }
      }
    }
  }
}
~~~