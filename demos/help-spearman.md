# help-spearman

- 功能说明：features/assistant/claw-spearman.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-spearman/。用本机构建的 Scholay 前端 b821a592e 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 包 MASS 的 Animals，28 行，全部使用；对照时去掉 Dipliodocus、Triceratops、Brachiosaurus。
- 结果：全部 28 种：Pearson −0.005341（P = 0.9785），取对数 0.779494，Spearman 0.716299（P = 1.8e-05），名次差平方和 1036.5；去掉三种恐龙：0.931850、0.960052、0.932872。
- 未应答的接口只有站点配置类读取。

数字由第 3 轮回复里的 R 代码算出（已实际运行）。画图脚本（参数是场景目录）：

```r
o <- commandArgs(TRUE)[1]
write.csv(MASS::Animals, "animals.csv"); d <- read.csv("animals.csv", row.names = 1); b <- "#3b6ea5"; r <- "#c0504d"
di <- c("Dipliodocus", "Triceratops", "Brachiosaurus"); k <- rownames(d) %in% di; cl <- ifelse(k, r, b)
zh <- c(Dipliodocus = "梁龙", Triceratops = "三角龙", Brachiosaurus = "腕龙", `African elephant` = "非洲象", `Asian elephant` = "亚洲象", Human = "人", Mouse = "小鼠")
dev <- function(f, h) { png(file.path(o, f), 1500, h, res = 170, type = "quartz") }
lab <- function(x, y, n, pos) text(x[n], y[n], zh[n], pos = pos, col = ifelse(n %in% di, r, "grey25"), cex = .95, xpd = NA)
dev("fig1.png", 840); par(mar = c(4.5, 5, 1, 1.5), family = "PingFang SC")
x <- setNames(d$body / 1000, rownames(d)); y <- setNames(d$brain, rownames(d))
plot(x, y, pch = 19, cex = 1.2, col = cl, las = 1, xlim = c(0, 92), ylim = c(-400, 6100), xlab = "体重（吨）", ylab = "脑重（克）"); abline(lm(y ~ x), lty = 2, col = "grey40")
lab(x, y, c("Brachiosaurus", "African elephant", "Asian elephant", "Human"), c(1, 4, 4, 4)); lab(x, y, "Dipliodocus", 4); lab(x, y, "Triceratops", 1); legend("topright", c("恐龙（3 种）", "其他动物（25 种）", "回归直线"), pch = c(19, 19, NA), lty = c(NA, NA, 2), col = c(r, b, "grey40"), bty = "n"); dev.off()
u <- setNames(rank(d$body), rownames(d)); v <- setNames(rank(d$brain), rownames(d))
dev("fig2.png", 900); par(mar = c(4.5, 4.8, 1, 1), family = "PingFang SC")
plot(u, v, pch = 19, cex = 1.3, col = cl, las = 1, xlim = c(0, 30), ylim = c(0, 30), xlab = "体重的名次（1 = 最轻）", ylab = "脑重的名次（1 = 最轻）"); abline(0, 1, lty = 2, col = "grey50")
segments(u[k], v[k], u[k], u[k], col = r, lty = 3); lab(u, v, di, c(1, 2, 1)); lab(u, v, "Human", 3); lab(u, v, "African elephant", 3); lab(u, v, "Mouse", 1)
legend("topleft", c("恐龙", "其他动物", "两个名次相同"), pch = c(19, 19, NA), lty = c(NA, NA, 2), col = c(r, b, "grey50"), bty = "n"); dev.off()
```
