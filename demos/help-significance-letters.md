# help-significance-letters

- 功能说明：features/assistant/claw-significance-letters.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-significance-letters/。用本机构建的 Scholay 前端 0bd9ae7ca 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 自带的 PlantGrowth，30 株，3 组各 10 株。
- 结果：F(2, 27) = 4.846，P = 0.0159；MSE = 0.3886，HSD = 0.6912；Tukey 校正后 P = 0.0120、0.198、0.391。
- 未应答的接口只有站点配置类读取。

计算脚本（R 4.6.2）：

```r
library(MASS); cat(R.version.string,"\n")
d <- PlantGrowth; write.csv(d,"plant_growth.csv",row.names=FALSE)
print(split(d$weight,d$group)); print(aggregate(weight~group,d,function(x)c(n=length(x),mean=mean(x),sd=sd(x),min=min(x),max=max(x))))
f <- aov(weight~group,d); print(summary(f)); t <- TukeyHSD(f)$group; print(t)
ms <- deviance(f)/27; q <- qtukey(.95,3,27); cat("MSE",ms,"q",q,"HSD",q*sqrt(ms/10),"\n")
print(shapiro.test(resid(f))); print(bartlett.test(weight~group,d))
print(pairwise.t.test(d$weight,d$group,p.adjust="none"))
print(kruskal.test(weight~group,d))
```

画图脚本（两个场景共用，参数依次是 help-significance-letters 和 help-friedman-test 的场景目录）：

```r
o <- commandArgs(TRUE); fam <- "PingFang SC"; b<-"#3b6ea5"; r<-"#c0504d"; g<-"#2e7d4f"
d <- read.csv("plant_growth.csv",stringsAsFactors=TRUE); m<-tapply(d$weight,d$group,mean); s<-tapply(d$weight,d$group,sd)
png(file.path(o[1],"fig1.png"),1500,1000,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family=fam); set.seed(3)
h<-barplot(m,ylim=c(0,7.4),names.arg=c("对照 ctrl","处理 1 trt1","处理 2 trt2"),col="#c9d6e6",border=NA,las=1,ylab="植株干重（g）",width=.7,space=.6)
arrows(h,m-s,h,m+s,angle=90,code=3,length=.08,lwd=2); points(h[as.integer(d$group)]+runif(30,-.17,.17),d$weight,pch=19,cex=.8,col=paste0(b,"cc"))
text(h,pmax(m+s,tapply(d$weight,d$group,max))+.35,c("ab","b","a"),cex=1.5,font=2); abline(h=0); dev.off()
png(file.path(o[1],"fig2.png"),1500,800,res=170,type="quartz"); par(mar=c(4.5,9,1,2),family=fam)
f<-aov(weight~group,d); hsd<-qtukey(.95,3,27)*sqrt(deviance(f)/27/10); v<-c(.865,.494,.371); y<-3:1
plot(NA,xlim=c(0,1),ylim=c(.5,3.7),yaxt="n",ylab="",xlab="两组平均数之差（g）",xaxs="i"); segments(0,y,v,y,lwd=12,lend=1,col=c(r,"#b8c4d2","#b8c4d2")); text(v+.02,y,sprintf("%.3f",v),adj=0)
abline(v=hsd,lty=2,lwd=2); text(hsd-.01,3.55,sprintf("HSD = %.3f",hsd),adj=1); axis(2,y,c("处理 2 减 处理 1","处理 2 减 对照","对照 减 处理 1"),las=1,tick=FALSE); dev.off()
R<-as.matrix(read.csv("rounding_times.csv")[,-1]); k<-t(apply(R,1,rank)); lab<-c("外绕 round","窄角 narrow","宽角 wide")
png(file.path(o[2],"fig1.png"),1500,1000,res=170,type="quartz"); par(mar=c(4,4.8,1,1),family=fam)
plot(NA,xlim=c(.8,3.2),ylim=range(R),xaxt="n",las=1,xlab="",ylab="跑垒用时（秒）"); axis(1,1:3,lab)
w<-R[,3]<R[,1]-1e-9; for(i in 1:22){lines(1:3,R[i,],col=if(w[i])paste0(b,"99") else paste0(r,"cc"),lwd=1.8,lty=if(w[i])1 else 2);points(1:3,R[i,],pch=19,cex=.7,col=if(w[i])b else r)}
legend("topright",c(sprintf("宽角比外绕快（%d 人）",sum(w)),sprintf("宽角比外绕慢（%d 人）",sum(!w))),col=c(b,r),lty=1:2,lwd=2,bty="n",inset=c(0,.12)); dev.off()
png(file.path(o[2],"fig2.png"),1500,900,res=170,type="quartz"); par(mar=c(4.5,7,3.5,1),family=fam)
z<-sapply(1:3,function(j)c(sum(k[,j]==1),sum(k[,j]==2),sum(k[,j]==2.5),sum(k[,j]==3))); cl<-c(g,"#a9c9b4","#e3d3b0",r)
h<-barplot(z[,3:1],horiz=TRUE,names.arg=rev(lab),las=1,col=cl,border="white",xlab="跑垒员人数（共 22 人）",xlim=c(0,22)); cs<-apply(z[,3:1],2,cumsum)
for(j in 1:3)for(i in 1:4)if(z[i,4-j]>0)text(cs[i,j]-z[i,4-j]/2,h[j],z[i,4-j],col=if(i%in%c(1,4))"white" else "black")
legend("top",c("第 1（最快）","第 2","并列 2.5","第 3（最慢）"),fill=cl,border=NA,horiz=TRUE,bty="n",xpd=TRUE,inset=c(0,-.14)); dev.off()
```
