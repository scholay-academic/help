# help-bland-altman

- 功能说明：features/assistant/claw-agreement-analysis.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-bland-altman/。用本机构建的 Scholay 前端 ff1a42388 渲染，不连线上；示例账号“林屿”是 stage.mjs 内置的虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：Bland 与 Altman 1986 年 Lancet 论文表 1，17 人，两台仪器各取第一次读数（https://www-users.york.ac.uk/~mb55/meas/ba.htm ）。
- 结果：r = 0.943；平均差 −2.12，标准差 38.77，一致性界限 −78.10 与 73.86；平均差 95% CI −22.05 至 17.81；界限的标准误取 √(3s²/n) = 16.28；配对 t = −0.225，df = 16，P = 0.825。原文用 ±2 个标准差，得 −79.7 与 75.5。
- 未应答的接口只有 config/code-snippets、config/system、config/promo/summary、invite/campaign、user/models，均为站点配置类读取。

计算与画图脚本（R 4.6.2）：

```r
d <- data.frame(subject=1:17,
 wright=c(494,395,516,434,476,557,413,442,650,433,417,656,267,478,178,423,427),
 mini=c(512,430,520,428,500,600,364,380,658,445,432,626,260,477,259,350,451))
write.csv(d,"pefr.csv",row.names=FALSE)
x <- d$wright; y <- d$mini; dd <- x-y; m <- (x+y)/2; n <- 17
b <- mean(dd); s <- sd(dd); lo <- b-1.96*s; hi <- b+1.96*s; t <- qt(.975,16)
cat("means",mean(x),mean(y),"r",cor(x,y),"\n"); print(cor.test(x,y)$conf.int)
cat("bias",b,"sd",s,"loa",lo,hi,"2sd",b-2*s,b+2*s,"\n")
cat("CI bias",b+c(-1,1)*t*s/sqrt(n),"SE",s/sqrt(n),"\n")
se <- s*sqrt(1/n+1.96^2/(2*(n-1))); cat("exact-ish SE",se,"approx SE",sqrt(3*s^2/n),"\n")
se <- sqrt(3*s^2/n); cat("CI lo",lo+c(-1,1)*t*se,"CI hi",hi+c(-1,1)*t*se,"\n")
print(t.test(x,y,paired=TRUE)); print(cor.test(dd,m)); print(shapiro.test(dd))
print(cbind(d,dd,m)); cat("outside",which(dd<lo|dd>hi),"abs>50",which(abs(dd)>50),"abs<=10",sum(abs(dd)<=10),"\n")
z <- 2*y; cat("double mini: r",cor(x,z),"bias",mean(x-z),"\n")
y50 <- y+50; cat("mini+50: r",cor(x,y50),"bias",mean(x-y50),"\n")
fam <- "PingFang SC"
png("fig1.png",1400,1100,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family=fam)
plot(x,y,pch=19,col="#3b6ea5",xlim=c(150,700),ylim=c(150,700),xlab="Wright 峰流速仪（L/min）",ylab="mini Wright 峰流速仪（L/min）",las=1); abline(0,1,lty=2)
text(560,520,"虚线：两台读数相等",adj=0,cex=.85); text(170,680,"r = 0.94，n = 17",adj=0); dev.off()
png("fig2.png",1500,1050,res=170,type="quartz"); par(mar=c(4.5,4.8,1,8),family=fam)
plot(m,dd,pch=19,col="#3b6ea5",xlim=c(200,660),ylim=c(-125,125),xlab="两台读数的平均值（L/min）",ylab="差值：Wright 减 mini（L/min）",las=1)
abline(h=0,col="grey70"); abline(h=b,lwd=2,col="#c0504d"); abline(h=c(lo,hi),lty=2,lwd=2,col="#c0504d")
mtext(sprintf(c("上限 %.1f","平均差 %.1f","下限 %.1f"),c(hi,b,lo)),4,line=.4,at=c(hi,b,lo),las=1,col="#c0504d",cex=.9)
i <- which(dd<lo|dd>hi); if(length(i)) text(m[i],dd[i]-12,paste0(i," 号"),cex=.85); dev.off()
```
