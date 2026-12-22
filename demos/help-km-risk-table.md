# help-km-risk-table

- 功能说明：features/assistant/claw-survival-curve.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-km-risk-table/。用本机构建的 Scholay 前端 ff1a42388 渲染，不连线上；示例账号“林屿”是 stage.mjs 内置的虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R survival 包 3.8.12 的 lung 数据，228 人，取 time、status、age、sex 四列。
- 结果：男 138 人死亡 112，女 90 人死亡 53；中位 270（212–310）与 426（348–550）天；1 年生存率 33.6% 与 52.6%；log-rank χ² = 10.3，P = 0.0013；status 弄反后中位 840 与 529 天，P = 0.01。
- 未应答的接口只有 config/code-snippets、config/system、config/promo/summary、invite/campaign、user/models，均为站点配置类读取。

计算与画图脚本（R 4.6.2）：

```r
library(survival); d <- lung[,c("time","status","age","sex")]; write.csv(d,"lung.csv",row.names=FALSE)
cat(R.version.string,as.character(packageVersion("survival")),"\n")
print(table(d$sex,d$status)); print(colSums(is.na(d))); print(range(d$time))
f <- survfit(Surv(time,status==2)~sex,d); print(f); print(summary(f,times=c(0,180,365,730)))
print(summary(f,times=seq(0,1000,200),extend=TRUE)$n.risk)
print(survdiff(Surv(time,status==2)~sex,d)); print(survdiff(Surv(time,status==2)~sex,d)$pvalue)
cx <- coxph(Surv(time,status==2)~sex,d); print(summary(cx)); print(cox.zph(cx))
print(survfit(Surv(time,status==1)~sex,d)); print(survdiff(Surv(time,status==1)~sex,d))
print(tapply(d$time,d$sex,mean)); print(tapply(d$time[d$status==2],d$sex[d$status==2],median))

library(survival); d <- read.csv("lung.csv"); d$dead <- d$status==2
f <- survfit(Surv(time,dead)~sex,data=d); col <- c("#3b6ea5","#c0504d")
png("km1.png",1500,1000,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family="PingFang SC")
plot(f,col=col,lty=c(1,2),lwd=2.5,mark.time=TRUE,xaxt="n",las=1,xlab="入组后天数",ylab="生存概率"); axis(1,seq(0,1000,200))
legend("topright",c("男（138 人，死亡 112）","女（90 人，死亡 53）"),col=col,lty=c(1,2),lwd=2.5,bty="n"); dev.off()
png("km2.png",1500,1300,res=170,type="quartz"); par(mar=c(9.5,6,1,1),family="PingFang SC")
plot(f,col=col,lty=c(1,2),lwd=2.5,mark.time=TRUE,xaxt="n",las=1,xlab="",ylab="生存概率"); axis(1,seq(0,1000,200)); mtext("入组后天数",1,line=2.4)
segments(0,.5,426,.5,lty=3); segments(c(270,426),0,c(270,426),.5,lty=3,col=col)
text(262,.04,"270 天",adj=1,col=col[1],cex=.9); text(434,.04,"426 天",adj=0,col=col[2],cex=.9)
legend("topright",c("男","女"),col=col,lty=c(1,2),lwd=2.5,bty="n"); text(1010,.74,"log-rank 检验 P = 0.001",adj=1,cex=.9)
r <- matrix(summary(f,times=seq(0,1000,200),extend=TRUE)$n.risk,ncol=2)
mtext("风险人数",1,line=4.6,at=-60,adj=1,cex=.9)
for(k in 1:2){mtext(c("男","女")[k],1,line=4.6+1.4*k,at=-60,adj=1,col=col[k]); mtext(r[,k],1,line=4.6+1.4*k,at=seq(0,1000,200),col=col[k])}
dev.off()
```
