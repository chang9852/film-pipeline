# Film Pipeline — AI影视创作总控台

一套基于 Codex Skills 的影视创作工作流系统。通过一个总控台调度四个专业模块，实现从角色设计到电影级分镜的全流程输出。

## 架构

`
film-pipeline/          ← 总控台（路由调度 + 一致性保持）
├── character-sheet/    ← 角色三视图
├── storyboard-9grid/   ← 九宫格电影分镜
├── action-director/    ← 动作导演（打点时间轴）
└── trailer-director/   ← 预告片导演（电影级生图Prompt）
`

## 模块说明

| 模块 | 功能 |
|------|------|
| film-pipeline | 总控台。分析输入意图，按剧本→角色→分镜→动作→预告片的顺序自动调度 |
| character-sheet | 角色三视图生成。正面+侧面+背面视图、面部特写、配色板 |
| storyboard-9grid | 九宫格电影分镜。每格附带 Nano Banana Pro 生图 prompt |
| action-director | 动作导演·打点架构师。精确到0.1秒，含顿帧+震颤+粒子 |
| trailer-director | 预告片导演。2.35:1画幅·85mm T1.8·ARRI镜头·胶片质感 |

## 安装

手工复制到 Codex skills 目录即可：

`ash
git clone https://github.com/chang9852/film-pipeline.git
xcopy /E film-pipeline\skills\* %USERPROFILE%\\.codex\\skills\\
`

或者用 npx：

`ash
npx skills install chang9852/film-pipeline -g -y
`

## 使用

直接说需求就行：

> "帮我全流程做一部短片：主角是一个赛博朋克女黑客..."
> "设计一个角色" → character-sheet
> "把这个剧本拆成九宫格分镜" → storyboard-9grid
> "一段 15 秒的打斗戏" → action-director
> "电影级生图 prompt" → trailer-director

## License

MIT
