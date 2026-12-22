Ice Tea Core 食物/药水效果覆盖配置
========================================

这个文件夹中的每个 .json 文件配置一个物品，支持子文件夹。
本目录位于 config/ice_tea_core/food_effects/；
同一模组文件夹下的 config/ice_tea_core/ice_tea_core.json5 是 Ice Tea Core 的主配置文件。
本文件只是说明，不会被加载；examples/ 目录中的 .json.example 文件也不会被加载。

一、物品 ID 从哪里来
--------------------
默认根据文件路径自动推导物品 ID：

  minecraft/apple.json              -> minecraft:apple
  minecraft/food/example.json       -> minecraft:food/example
  apple.json                        -> minecraft:apple
  modid/tomato.json                 -> modid:tomato

如果文件名或路径不方便表示物品 ID，可以在文件中用 "item" 字段显式指定：

  {
    "item": "modid:custom_food",
    "food": { "nutrition": 8 }
  }

二、字段说明
------------
food:
  nutrition       恢复的饥饿值（整数，不能为负）
  saturation      恢复的饱和度（小数，不能为负）
  can_always_eat  饥饿值已满时是否仍可食用（true/false）

  以上字段都可以省略；省略的字段会保留物品原有的食物属性。
  给本来不是食物的物品配置 food 后，它会变成可食用物品。

effects:
  食用物品时触发的状态效果列表，会替换物品原有的食用效果。
  省略 effects 字段：保留原有效果。
  effects 为空数组 []：清除所有食用效果。

  每个效果对象支持：
    effect          药水效果 ID，例如 minecraft:regeneration
    duration_ticks  持续时间（游戏刻，20 刻 = 1 秒；-1 表示无限）
    amplifier       等级（0 = I 级，1 = II 级，以此类推，默认 0）
    probability     触发概率（0.0 ~ 1.0，默认 1.0）


三、完整示例
------------
文件 config/ice_tea_core/food_effects/minecraft/apple.json：

  {
    "food": {
      "nutrition": 6,
      "saturation": 9.6,
      "can_always_eat": true
    },
    "effects": [
      {
        "effect": "minecraft:regeneration",
        "duration_ticks": 100,
        "amplifier": 0,
        "probability": 1.0
      }
    ]
  }

更多示例请查看本目录下的 examples/ 文件夹：
  examples/minecraft/apple.json.example
  examples/modid/custom_item.json.example
  examples/clear_effects.json.example

使用时把示例文件复制到合适的位置，并去掉 .example 后缀即可。


四、提示
--------
- 字段名使用 snake_case，例如 can_always_eat、duration_ticks。
- 支持标准 JSON 和 JSON5（可以写注释、尾随逗号、不加引号的键名），
  文件夹中的 .json5 文件也会被读取。
- 物品 ID 或效果 ID 不存在时会被跳过并在日志中警告，不会导致启动失败。
- 如果同一个物品配置了多次，按路径排序后最后读取的配置生效，并会输出警告。
- 修改配置后需要重启游戏生效；客户端和服务端分别读取各自的配置。
- 只支持本文件夹中的单物品配置文件；旧的单文件配置已不再读取。
