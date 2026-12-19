# Character 20001 English translation draft

Status: draft only. IDs, animation names, sound names, and trigger fields must remain unchanged in any future localization patch. The English wording below is a translation proposal, not a claim that the app already supports English.

## Animation/action records

| Action ID | Animation | Chinese label | Proposed English label | Trigger/context |
|---:|---|---|---|---|
| 1001 | `a-ssj-action-10` | 您有事吗 | Need something? | Tap head |
| 1002 | `a-ssj-action-11` | 悄悄话 | A little secret? | Tap head |
| 1003 | `a-ssj-action-12` | 摸头免疫 | Immune to head pats | Tap head |
| 1004 | `a-ssj-action-20` | 雕虫小技 | Cute trick | Tap hand |
| 1005 | `a-ssj-action-21` | 有偿摸手 | Hand-holding costs extra | Tap hand |
| 1006 | `a-ssj-action-22` | 静电发生 | Static shock | Tap hand |
| 1007 | `a-ssj-action-30` | 臭猪 | You stinky pig | Tap neck/collar |
| 1008 | `a-ssj-action-31` | 乖小孩 | Good kid | Tap neck/collar |
| 1009 | `a-ssj-action-32` | 逮捕程序 | Arrest protocol | Tap neck/collar |
| 1010 | `a-ssj-action-40` | 生气了 | I'm angry | Tap belly |
| 1011 | `a-ssj-action-41` | 没吃饱呢 | I'm still hungry | Tap belly |
| 1012 | `a-ssj-action-42` | 腰带坏了 | My belt broke | Tap belly |
| 1013 | `a-ssj-action-50` | 痒痒 | Ticklish | Tap leg |
| 1014 | `a-ssj-action-51` | 拒绝痒痒 | No more tickling | Tap leg |
| 1015 | `a-ssj-action-52` | 不怕痒痒 | I'm not afraid of tickling | Tap leg |
| 1016 | `a-ssj-action-60` | 不说话了 | Going quiet | Mute |
| 1017 | `a-ssj-action-61` | 开始充电 | Charging up | Charging state |
| 1018 | `a-ssj-action-62` | 我回来了 | I'm back | Return to desktop |
| 1019 | `a-ssj-action-70` | 认真摸鱼 | Expert-level procrastination | Idle |
| 1020 | `a-ssj-action-71` | 凉风习习 | A cool breeze | Wind weather |
| 1021 | `a-ssj-action-72` | 春风化雨 | Gentle spring rain | Rain weather |
| 1022 | `a-ssj-action-73` | 大雪纷飞 | Let it snow | Snow weather |
| 1023 | `a-ssj-action-74` | 保护失控 | Protection malfunction | Special action |
| 1024 | `a-ssj-action-75` | 电脑死机 | Computer frozen | Special action |
| 1025 | `a-ssj-action-76` | 待机 | Standby | Emotion action |
| 1026 | `a-ssj-action-77` | 情绪动作 | Mood animation | Emotion action |
| 1027 | `a-ssj-action-80` | 打哈欠 | Yawning | Idle |
| 1028 | `a-ssj-action-81` | 谁在懒床 | Who's still in bed? | Morning alarm 1 |

## Dialogue strings from character info

| Action ID | Chinese dialogue | Proposed English dialogue |
|---:|---|---|
| 1001 | 指挥官，有什么事吗？ | Commander, what do you need? |
| 1002 | 是想和我说悄悄话吗？ | Did you want to tell me a secret? |
| 1003 | 我对摸头杀免疫哦！ | Head pats don't work on me! |
| 1004 | 别以为人家不知道你在想些什么！ | Don't think I can't tell what you're thinking! |
| 1005 | 乱摸女孩子的手，会有惩罚哦。 | Touching a girl's hand without permission comes with a penalty. |
| 1006 | 好像被电了一下，是我的错觉吗？ | Was that a static shock, or did I imagine it? |
| 1008 | 计划抓一个不乖的小孩，去喂鲨鱼！ | I'll catch a naughty kid and feed them to the shark! |
| 1009 | 逮捕程序准备完毕，立即运行！ | Arrest protocol ready. Execute immediately! |
| 1010 | 别闹了！ | Stop that! |
| 1011 | 咦……是我吃太多了吗？ | Huh… did I eat too much? |
| 1012 | 糟糕，不会扣不上了吧？ | Uh-oh. What if I can't fasten it? |
| 1013 | 哎呀，走开啦！ | Hey! Go away! |
| 1014 | 啊哈哈，好痒，别戳啦！ | Hahaha, that tickles! Stop poking me! |
| 1015 | 啊哈哈，我才不怕痒呢！ | Hahaha, I'm not ticklish at all! |

Note: IDs 1007 and 1016-1028 do not have dialogue entries in this particular dialogue table. They may be animation-only, muted, state-driven, or have dialogue stored elsewhere.

## Additional action-sound dialogue JSON

These entries are from `assets/heisha/heisha.unity.actionsound.json`. They are separate from the character's 20001 animation configuration.

| Action ID | Chinese title | Proposed English title | Chinese line | Proposed English line |
|---:|---|---|---|---|
| 1001 | 有什么事... | Need something...? | 指挥官，有什么事吗？ | Commander, what do you need? |
| 1002 | 你想做什么... | What are you up to...? | 别以为人家不知道...你在想些什么！ | Don't think I don't know what you're thinking...! |
| 1003 | 原谅你吧... | I'll let you off... | 哎呀，指挥官 真是..原谅你吧～ | Honestly, Commander... fine, I'll forgive you. |
| 1004 | 别闹别闹... | Stop teasing me... | 哈哈哈～ 别闹啦～ | Hahaha, stop it already~ |
| 1005 | 我很拒绝... | I refuse... | 诶！不要啦 | Hey! Don't! |
| 1007 | 诶!你干嘛! | Hey! What are you doing?! | 哎呀，走开啦！ | Hey! Get away from me! |

## Implementation cautions

- Preserve all action IDs, animation IDs, audio IDs, asset paths, and trigger types.
- Do not rename `a-ssj-action-*` or `a-ssj-sound-*` assets.
- Do not replace the audio groups until their spoken language and exact action mapping are verified.
- Confirm whether these text fields are consumed directly by the UI or copied into a server-side/resource cache before patching.
