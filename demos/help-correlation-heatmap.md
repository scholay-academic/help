# help-correlation-heatmap

- 功能说明：features/assistant/claw-correlation-heatmap.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-correlation-heatmap/。用本机构建的 Scholay 前端 06de6a541 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 自带的 attitude，30 行 7 列。
- 结果：21 对相关；处理投诉与总体评价 r = 0.8254；原始 P < 0.05 的 13 对，Holm 校正后 9 对；临界 |r| = 0.3610（n = 30）；Spearman 0.832 和 0.048。
- 未应答的接口只有站点配置类读取。

计算脚本（两个场景共用）：

```r
write.csv(attitude,"attitude.csv",row.names=FALSE)
write.csv(data.frame(state=rownames(state.x77),state.x77),"state_x77.csv",row.names=FALSE)
d<-read.csv("attitude.csv"); str(d); print(sapply(d,range)); print(colSums(is.na(d)))
R<-cor(d); print(round(R,3)); RS<-cor(d,method="spearman"); print(round(RS,2))
id<-which(lower.tri(R),arr.ind=TRUE); p<-apply(id,1,function(k)cor.test(d[[k[1]]],d[[k[2]]])$p.value)
o<-data.frame(a=names(d)[id[,1]],b=names(d)[id[,2]],r=R[id],p=p,holm=p.adjust(p,"holm"),bh=p.adjust(p,"BH"),rs=RS[id]);print(cbind(o[order(o$p),1:2],signif(o[order(o$p),3:7],4)))
cat("n raw",sum(o$p<.05),"holm",sum(o$holm<.05),"bh",sum(o$bh<.05),"\n"); t<-qt(.975,28);cat("rcrit",t/sqrt(28+t^2),"tcrit",t,"exp",21*.05,"\n")
print(cor.test(d$rating,d$complaints)); print(cor.test(d$rating,d$learning))
cat("==== state\n"); s<-read.csv("state_x77.csv"); str(s)
x<-s$Income;y<-s$Life.Exp;z<-s$HS.Grad
print(cor.test(x,y)); cat(cor(x,z),cor(y,z),"\n")
pc<-function(x,y,z){r<-cor(resid(lm(x~z)),resid(lm(y~z)));df<-length(x)-3;t<-r*sqrt(df/(1-r^2));zz<-atanh(r)+c(-1,1)*1.96/sqrt(length(x)-1-3);c(r=r,t=t,df=df,p=2*pt(-abs(t),df),lo=tanh(zz[1]),hi=tanh(zz[2]))}
print(pc(x,y,z)); print(pc(z,y,x)); cat("illit",pc(x,y,s$Illiteracy),"\nmurder",pc(x,y,s$Murder),"\n")
cat("formula",(cor(x,y)-cor(x,z)*cor(y,z))/sqrt((1-cor(x,z)^2)*(1-cor(y,z)^2)),"\n")
cat("rounded",(.340-.620*.582)/sqrt((1-.620^2)*(1-.582^2)),"\n")
k<-s$state!="Alaska"; print(cor(x[k],y[k])); print(pc(x[k],y[k],z[k])); print(pc(rank(x),rank(y),rank(z))); print(cor(x,y,method="spearman"))
print(coef(lm(x~z)));print(coef(lm(y~z))); print(summary(lm(y~x+z))$coef)
g<-cut(rank(z,ties="first"),c(0,17,33,50),labels=1:3); print(tapply(z,g,range)); print(table(g)); for(i in 1:3)cat(i,cor(x[g==i],y[g==i]),mean(x[g==i]),mean(y[g==i]),"\n")
print(s[s$state%in%c("Alaska","Utah","Mississippi"),c("state","Income","Life.Exp","HS.Grad")])
```

画图脚本（两个场景共用，参数依次是 help-correlation-heatmap 和 help-partial-correlation 的场景目录）：

```r
o <- commandArgs(TRUE); fam <- "PingFang SC"; b <- "#3b6ea5"; r <- "#c0504d"
d <- read.csv("attitude.csv"); R <- cor(d); n <- ncol(d)
zh <- c("总体评价","处理投诉","不搞特权","学习机会","按绩加薪","批评过严","晋升")
lab <- paste(zh, names(d))
id <- which(lower.tri(R), arr.ind = TRUE)
p <- apply(id, 1, function(k) cor.test(d[[k[1]]], d[[k[2]]])$p.value); h <- p.adjust(p, "holm")
pal <- colorRampPalette(c("#2f6db3","#ffffff","#c0392b"))(201)
png(file.path(o[1],"fig1.png"),1500,980,res=170,type="quartz"); par(mar=c(3.6,8.6,.6,5),family=fam)
plot(NA,xlim=c(.5,6.5),ylim=c(7.5,1.5),axes=FALSE,xlab="",ylab="",xaxs="i",yaxs="i")
for(i in seq_along(p)){ro<-id[i,1];co<-id[i,2];v<-R[ro,co]; rect(co-.5,ro-.5,co+.5,ro+.5,col=pal[round(100*v)+101],border="white",lwd=2)
 text(co,ro,paste0(sprintf("%.2f",v),if(h[i]<.05)"*" else ""),cex=1.05,col=if(abs(v)>.75)"white" else "black")}
axis(2,2:7,lab[2:7],las=1,tick=FALSE,line=-.6); axis(1,1:6,sub(" ","\n",lab[1:6]),tick=FALSE,line=.6,cex.axis=.9)
yy<-seq(7.2,2.2,length=202); par(xpd=NA); rect(6.75,yy[-202],6.95,yy[-1],col=pal,border=NA); at<-c(-1,-.5,0,.5,1); text(7.02,7.2-(at+1)/2*5,at,adj=0); text(6.85,1.9,"r")
dev.off()
png(file.path(o[1],"fig2.png"),1500,800,res=170,type="quartz"); par(mfrow=c(1,2),mar=c(4.5,4.6,2.6,1),family=fam)
for(k in list(c("complaints","处理投诉 complaints（%）"),c("critical","批评过严 critical（%）"))){plot(d[[k[1]]],d$rating,pch=19,col=paste0(b,"bb"),las=1,xlab=k[2],ylab="总体评价 rating（%）",main=sprintf("r = %.2f",cor(d[[k[1]]],d$rating)),font.main=1);abline(lm(d$rating~d[[k[1]]]),col=r,lwd=2)}
dev.off()
s <- read.csv("state_x77.csv"); x<-s$Income;y<-s$Life.Exp;z<-s$HS.Grad
g<-cut(z,c(0,50,60,100),right=FALSE,labels=FALSE); cl<-c("#d9a441","#7fa8c9","#1f4e79")
print(table(g)); for(i in 1:3)cat(i,cor(x[g==i],y[g==i]),cor.test(x[g==i],y[g==i])$p.value,"\n"); k<-s$state!="Alaska";cat("noAK top",cor(x[g==3&k],y[g==3&k]),"\n")
png(file.path(o[2],"fig1.png"),1500,860,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family=fam)
plot(x,y,pch=19,cex=1.2,col=cl[g],las=1,xlab="人均收入 Income（美元）",ylab="预期寿命 Life.Exp（岁）"); abline(lm(y~x),col=r,lwd=2)
i<-which(s$state=="Alaska"); text(x[i],y[i],"阿拉斯加",pos=1,cex=.85)
legend("topleft",c("不到 50%","50%～60%","60% 及以上"),title="高中毕业率",pch=19,col=cl,bty="n",inset=c(.02,.02)); dev.off()
png(file.path(o[2],"fig2.png"),1500,860,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family=fam)
rx<-resid(lm(x~z));ry<-resid(lm(y~z)); plot(rx,ry,pch=19,cex=1.2,col=paste0(b,"cc"),las=1,xlab="收入扣除高中毕业率后剩下的部分（美元）",ylab="寿命扣除高中毕业率后剩下的部分（岁）")
abline(h=0,v=0,lty=3,col="grey60"); abline(lm(ry~rx),col=r,lwd=2); text(rx[i],ry[i],"阿拉斯加",pos=2,cex=.85); legend("bottomleft",sprintf("偏相关系数 r = %.2f",cor(rx,ry)),bty="n"); dev.off()
```
