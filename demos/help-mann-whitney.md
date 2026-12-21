# help-mann-whitney

- 生成方式：科研助手会话场景（sessionId claw-demo-mann-whitney），三轮问答，回复里 3 张图 fig1–fig3.png 放在 Center 的 scenes/help-mann-whitney/。用本机构建的 Scholay 前端 3d441fed6 渲染，示例账号“林屿”是 stage.mjs 内置的虚构用户。`scene.mjs help-mann-whitney` 出 7 张：开头、第 1–3 轮对话、第 1 轮的两张图、第 2 轮的图。
- 编排的对话，不是线上实际运行的会话；对话里的数字和图都由下面的 R 脚本用 R 4.x 自带的 airquality 数据实际算出、画出（不用随机数，散点图的横向抖动除外）。工具调用写成 run_python，与栏目其他方法场景同一格式。
- 数据：R datasets 包 airquality（纽约 1973 年 5–9 月每日空气测量，出处 New York State Department of Conservation 与 National Weather Service；Chambers 等 1983）。取 Month 为 5 和 8 的 Ozone，去掉缺失后各 26 天（各缺 5 天）。
- 结果：中位数 5 月 18、8 月 52 ppb；均值 23.6 与 60.0；标准差 22.2 与 39.7。合并排秩（有 11 个重复值，取平均秩）：秩和 478.5 与 899.5，平均秩 18.4 与 34.6。wilcox.test(8 月, 5 月, conf.int = TRUE, exact = FALSE)：W = 548.5，p = 0.0001208，Hodges–Lehmann 估计 32.0，95% CI 15.0 至 53.0。676 对差值：8 月更高 546，相等 5，5 月更高 125；(546 + 2.5)/676 = 0.811。中位数之差 34。Welch t（原始）：差 36.35，95% CI 18.31 至 54.38，p = 0.00022；Welch t（取对数）：几何均值比 2.81，95% CI 1.74 至 4.53，p = 6.9 × 10⁻⁵。
- 未应答的接口只有 config/code-snippets、config/system、config/promo/summary、invite/campaign、user/models，均为站点配置类读取。

画图与计算脚本（mw.R）：

```r
d <- subset(airquality, Month %in% c(5,8) & !is.na(Ozone))
x <- d$Ozone[d$Month==5]; y <- d$Ozone[d$Month==8]
cat("n", length(x), length(y), "\n")
cat("NA May/Aug", sum(is.na(airquality$Ozone[airquality$Month==5])), sum(is.na(airquality$Ozone[airquality$Month==8])), "\n")
print(summary(x)); print(summary(y))
r <- rank(c(x,y)); cat("rank sums", sum(r[1:length(x)]), sum(r[-(1:length(x))]), "mean ranks", mean(r[1:length(x)]), mean(r[-(1:length(x))]), "\n")
cat("ties:", sum(duplicated(c(x,y))), "\n")
w <- wilcox.test(y, x, conf.int=TRUE, exact=FALSE); print(w)
W <- w$statistic; cat("P(Aug>May)+0.5ties =", W/(length(x)*length(y)), "\n")
dd <- outer(y, x, "-"); cat("pairs", length(dd), "Aug>May", sum(dd>0), "ties", sum(dd==0), "median diff", median(dd), "\n")
cat("median diff of medians", median(y)-median(x), "mean diff", mean(y)-mean(x), "\n")
print(t.test(y,x)); print(t.test(log(y),log(x)))
cat("sd", sd(x), sd(y), "\n")
png("fig1.png", 1400, 900, res=160); par(mar=c(4.5,4.5,1,1), family="PingFang SC")
stripchart(Ozone ~ factor(Month, labels=c("5 月","8 月")), data=d, vertical=TRUE, method="jitter", jitter=0.12, pch=19, col=c("#3b6ea5aa","#c0504daa"), ylab="臭氧（ppb）", xlab="", family="PingFang SC")
segments(c(0.75,1.75), c(median(x),median(y)), c(1.25,2.25), lwd=3)
text(1.27, median(x), paste0("中位数 ", median(x)), adj=0, cex=.9); text(1.73, median(y), paste0("中位数 ", median(y)), adj=1, cex=.9)
dev.off()
png("fig2.png", 1400, 700, res=160); par(mar=c(4.5,1,1,1))
rr <- r; g <- rep(c(1,2), c(length(x),length(y)))
plot(rr, ifelse(g==1, 1, 2), pch=19, col=c("#3b6ea5","#c0504d")[g], ylim=c(0.5,2.5), yaxt="n", xlab="两个月合在一起排的秩（1 = 最低）", ylab="", family="PingFang SC")
text(2, c(1.35,2.35), c(sprintf("5 月：秩和 %g，平均秩 %.1f", sum(rr[g==1]), mean(rr[g==1])), sprintf("8 月：秩和 %g，平均秩 %.1f", sum(rr[g==2]), mean(rr[g==2]))), adj=0, family="PingFang SC")
dev.off()
png("fig3.png", 1400, 900, res=160); par(mar=c(4.5,4.5,1,1), family="PingFang SC")
hist(dd, breaks=seq(floor(min(dd))-5, ceiling(max(dd))+5, by=10), col="#ddddee", border="white", main="", xlab="每一对（8 月某天减 5 月某天）的臭氧差（ppb）", ylab="配对数", family="PingFang SC")
abline(v=0, lty=2); abline(v=w$estimate, lwd=3, col="#c0504d")
legend("topright", c(sprintf("676 个差值的中位数 %.1f", w$estimate), "差为 0"), lty=c(1,2), lwd=c(3,1), col=c("#c0504d","black"), bty="n", text.font=1)
dev.off()
```
