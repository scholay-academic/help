# help-error-bars

- 功能说明：features/assistant/claw-error-bars.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-error-bars/。用本机构建的 Scholay 前端 b821a592e 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 自带的 ToothGrowth，60 行，全部使用。
- 结果：各组均值、标准差、标准误、置信区间半宽见第 1 轮的表；Welch t 检验 P：VC 0.5 与 OJ 0.5 为 0.006359，OJ 1 与 VC 2 为 0.096526，OJ 1 与 OJ 2 为 0.039195（均值差的 95% 置信区间 0.1886～6.5314）。
- 未应答的接口只有站点配置类读取。

数字由第 3 轮回复里的 R 代码算出（已实际运行）。画图脚本（参数是场景目录）：

```r
o <- commandArgs(TRUE)[1]
write.csv(ToothGrowth, "toothgrowth.csv", row.names = FALSE)
d <- read.csv("toothgrowth.csv"); d$g <- paste(d$supp, d$dose); b <- "#3b6ea5"; r <- "#c0504d"
g <- c("OJ 0.5", "OJ 1", "OJ 2", "VC 0.5", "VC 1", "VC 2"); cl <- rep(c(r, b), each = 3)
s <- as.data.frame(t(sapply(g, function(k) { x <- d$len[d$g == k]; n <- length(x); se <- sd(x) / sqrt(n)
  c(m = mean(x), SD = sd(x), SE = se, CI = qt(.975, n - 1) * se) })))
dev <- function(f, h) { png(file.path(o, f), 1500, h, res = 170, type = "quartz") }
x <- c(1, 2, 3, 4.6, 5.6, 6.6)
dev("fig1.png", 780); par(mfrow = c(1, 3), mar = c(4.6, 4.6, 2.6, .6), family = "PingFang SC", cex = .82)
for (k in c("SD", "SE", "CI")) {
  plot(NA, xlim = c(.5, 7.1), ylim = c(0, 36), axes = FALSE, xlab = "剂量（毫克/天）", ylab = if (k == "SD") "成牙本质细胞长度" else "", main = c(SD = "上下各 1 个标准差", SE = "上下各 1 个标准误", CI = "均值的 95% 置信区间")[k], font.main = 1)
  axis(1, x, rep(c("0.5", "1", "2"), 2)); axis(2, seq(0, 35, 5), las = 1); box(); set.seed(1)
  for (i in 1:6) { v <- d$len[d$g == g[i]]; points(x[i] + runif(10, -.25, .25), v, pch = 19, cex = .6, col = "grey75") }
  arrows(x, s$m - s[[k]], x, s$m + s[[k]], angle = 90, code = 3, length = .05, lwd = 2, col = cl); points(x, s$m, pch = 19, cex = 1.2, col = cl)
  text(c(2, 5.6), 1, c("橙汁 OJ", "抗坏血酸 VC"), col = c(r, b), cex = .95)
}
dev.off()
P <- list(c("VC 0.5", "OJ 0.5", "SD"), c("OJ 1", "VC 2", "SE"), c("OJ 1", "OJ 2", "CI"))
ti <- c("标准差的棒重叠", "标准误的棒不重叠", "95% 置信区间重叠")
dev("fig2.png", 740); par(mfrow = c(1, 3), mar = c(3, 4.6, 4.2, .6), family = "PingFang SC", cex = .82)
for (j in 1:3) { p <- P[[j]]; q <- s[p[1:2], ]; e <- q[[p[3]]]; lo <- q$m - e; hi <- q$m + e
  pv <- t.test(d$len[d$g == p[1]], d$len[d$g == p[2]])$p.value; c2 <- ifelse(substr(p[1:2], 1, 2) == "OJ", r, b)
  yl <- range(lo, hi) + c(-1, 1) * diff(range(lo, hi)) * .12
  plot(NA, xlim = c(.5, 2.5), ylim = yl, axes = FALSE, xlab = "", ylab = if (j == 1) "成牙本质细胞长度" else "")
  L <- sort(c(lo[2], hi[1])); rect(.4, L[1], 2.6, L[2], col = if (j == 2) "#f0f0f0" else "#fbe9b8", border = NA)
  axis(1, 1:2, p[1:2]); axis(2, las = 1); box(); arrows(1:2, lo, 1:2, hi, angle = 90, code = 3, length = .08, lwd = 2.5, col = c2); points(1:2, q$m, pch = 19, cex = 1.5, col = c2)
  title(main = sprintf("%s\nP = %s", ti[j], format(round(pv, 3), nsmall = 3)), font.main = 1)
  cat(p, sprintf("%.2f", c(lo[1], hi[1], lo[2], hi[2])), pv, "\n") }
dev.off(); print(round(s, 2))
```
