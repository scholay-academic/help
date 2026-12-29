# help-aic-bic

- 功能说明：features/assistant/claw-aic-bic.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-aic-bic/。用本机构建的 Scholay 前端 06de6a541 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 包 MASS 的 cement，13 行，x1～x4 和 y 全部使用。
- 结果：x1 + x2 残差平方和 57.9045，AIC 64.3124，BIC 66.5722，AICc 69.3124；x1 + x2 + x4 为 47.9727、63.8663、66.6910、72.4377；四个变量为 47.8636、65.8367、69.2264、79.8367；extractAIC 与 AIC 相差 38.892。
- 未应答的接口只有站点配置类读取。

表格和系数由第 3 轮回复里的 R 代码算出（已实际运行）。画图脚本（参数是场景目录）：

```r
o <- commandArgs(TRUE)[1]; library(MASS); write.csv(cement, "cement.csv", row.names = FALSE)
d <- read.csv("cement.csv"); n <- nrow(d); b <- "#3b6ea5"; r <- "#c0504d"
s <- unlist(lapply(1:4, function(k) combn(names(d)[1:4], k, simplify = FALSE)), FALSE)
t <- do.call(rbind, lapply(s, function(v) { f <- lm(reformulate(v, "y"), d)
  data.frame(m = paste(v, collapse = " + "), p = length(v), R2 = summary(f)$r.squared, AIC = AIC(f), BIC = BIC(f)) }))
dev <- function(f, h) { png(file.path(o, f), 1500, h, res = 170, type = "quartz") }
dev("fig1.png", 860); par(mar = c(4.5, 4.8, 1, 1), family = "PingFang SC")
best <- do.call(rbind, lapply(split(t, t$p), function(q) q[which.max(q$R2), ]))
plot(t$p, t$R2, pch = 19, cex = 1.2, col = paste0(b, "88"), xlim = c(.7, 4.4), ylim = c(.2, 1.08), axes = FALSE, xlab = "模型里的成分个数", ylab = expression(R^2))
axis(1, 1:4); axis(2, seq(.2, 1, .2), las = 1); box(); lines(best$p, best$R2, col = r, lwd = 2.5); points(best$p, best$R2, pch = 19, cex = 1.3, col = r)
text(best$p, best$R2 + c(.05, .045, .045, .045), sprintf("%s\n%.3f", best$m, best$R2), cex = .8, col = r, adj = c(.5, 0), xpd = NA)
legend("bottomright", c("一个模型", "同样个数里最高的"), pch = 19, col = c(paste0(b, "88"), r), lty = c(NA, 1), lwd = 2, bty = "n", inset = .02); dev.off()
q <- head(t[order(t$AIC), ], 6); a <- q$AIC - min(t$AIC); z <- q$BIC - min(t$BIC); y <- 6:1
dev("fig2.png", 800); par(mar = c(4.5, 9, 2.6, 1.5), family = "PingFang SC")
plot(NA, xlim = c(0, 4), ylim = c(.6, 6.4), axes = FALSE, xlab = "比最小值高多少（0 = 最小）", ylab = "")
abline(h = y, col = "grey90"); abline(v = 2, lty = 3, col = "grey40"); axis(1, 0:4); axis(2, y, q$m, las = 1, tick = FALSE); box()
segments(a, y, z, y, col = "grey60", lwd = 2); points(a, y, pch = 19, cex = 1.6, col = b); points(z, y, pch = 17, cex = 1.5, col = r)
legend("top", c("AIC", "BIC"), pch = c(19, 17), col = c(b, r), horiz = TRUE, bty = "n", xpd = NA, inset = c(0, -.13)); dev.off()
print(cbind(q, a, z))
```
