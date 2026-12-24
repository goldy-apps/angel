# DOT 上线指令｜Angel 20261225-0746
1. 复核唯一正式通用规则本；确认目标仓库 goldy-apps/angel main 完整 SHA 仍为 d6ec964859d9411090e30eb414388ef35f5e185d；基准有变先检查差异。
2. 核对 Goldy 已确认中英品牌和头像；中央品牌登记表仅增加 angel（不重写已有条目，禁止改其他母版）；通知 wakeEnabled=false，未开通通知能力。
3. 提交本包初始页面、样式、原图、图标、双语 manifest 与交付记录。保留原 README，不覆盖其他仓库。
4. 经授权将 GitHub Pages 设置 Deploy from a branch → main → / (root)。不要改原总站域名，不部署 Render，不新增收费服务。
5. 核验 Pages HTTP 200、当前版本号、原图、loader 状态 ready、双语、安装名称及图标、移动尺寸；实机与真实登录完成前只报告初始预览上线，业务未接入。
6. 如需回滚仅撤回本次新增文件和对应品牌登记；不重置分支、不更改其他 App。
