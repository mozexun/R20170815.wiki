Welcome to the R20170815 wiki!
第一课 R语言基础知识
1.使用R命令安装R包
install.packages("")
2.最好先设置工作目录，这样的话加载数据和保存数据更方便
3.数据对象：类型（Type）；值（Value）；变量名称（Name）
4.根据数据分析需求选择类型：
(1)标量（Scalar）：赋值，仅限一个值，用“=”或“<-”表示。可以是数字，公式，字符（用引号），逻辑值。
a<-2|a=2
(2)向量（Vector）：赋值，可有多个值，用“=”或“<-”表示。可以是数字，公式，字符（用引号），逻辑值。
第一，使用函数c生成向量。
>a<-c(1,2,3,4)
>a/max(a)
第二，使用函数rep(),seq(),":"生成向量。
>d<-rep(2,4)
>d
>[1]2 2 2 2 
>d<-seq(2,10,by=2)
>d
>[1]2 4 6  10
>d<-c(1:5)
>d
>1 2 3 4 5
第三，使用函数scan读取数据
>Sdata<-scan("scan.txt")
Read 6 items
>Sdata
[1]1 2 3 4 54 5
*[]操作符--提取数据，可用于向量，数据框，列表等数据对象
提取单个元素：
> a<-c(0.04,0.65,0.03,0.94,0.05)
> a[1]
[1]1
>a[c(1)]
提取子序列：
>a[2:4]
[1]2 3 4
>a[c(1,3,5)]
>a[a<0.05]
>a[-c(1,3,5)]
添加元素：
>a<-c(0.04,0.65,0.03,0.94,0.05)
>a[6]=0.6
>a
[1]0.04,0.65,0.03,0.94,0.05,0.06
用append()函数添加元素：
>a<-c(0.04,0.65,0.03,0.94,0.05)
>a<-append(a,0.6,2)
>a
[1]0.04,0.65,0.60,0.03,0.94,0.05
>a<-append(a,c(7,8,9),3)
>a
[1]1 2 6 7 8 9 4 5 
第四，向量的运算：
>a<-c(2,2,3,5,7)
>a<-a+2
[1]4 4 5 7 9 
>b<-c(2,0,4)
>a+b
[1]4 2 7 7 7(如果两个向量数目不同，系统做循环运算)
第五，其他常用操作：
>unique(a)@@@@@去重
[1]2 3 5 7 
>sort(a)
[1]2 2 3 5 7
第五，向量的分组：
>a<-seq(1,20)
>split(a,c("A","B","C","D"))
$`A`
[1]1 5 9 13 17
$`B`
[1]2 6 10 14 18
$`C`
[1]3 7 11 15 19
$`D`
[1]4 8 12 16 20
(3)因子（Factors）：是一种特殊类型的字符向量。创建步骤：a.创建一个字符向量或整数向量；b.使用factor()函数将其转为因子
>f<-c("High","Low","High","Medium","Low")
>f<-factor(f)
>f
[1]High Low High Medium Low
Levels:High Low Medium[这个作用就在于，可以用来对数据进行分组，比如实验组和对照组]
(4)矩阵（Matrix）：二维数组，用函数matrix()创建一个矩阵。
>y<-matrix(1:10,nrow=2,ncol=5)
>y
   [,1][,2][,3][,4][,5]
[1,] 1   3   5   7   9
[2,] 2   4   6   8   10
(5)数组（Array）：与矩阵类似，但多于二维。用函数array()创建一个数组。
>z<-array(1:16,c(2,4,2))
>z
,,1
   [,1][,2][,3][,4]
[1,] 1   3   5   7
[2,] 2   4   6   8
,,2
   [,1][,2][,3][,4]
[1,] 9   11  13  15
[2,] 10  12  14  16
(6)数据框（Data Frame）：与矩阵类似，也是二维，不同的是，数据框中各列的数据类型可以不同，但是长度必须相同。
第一，使用data.frame()创建数据框：
>patientID<-c(1,2,3,4)
>age<-c(25,34,28,52)
>diabetes<-c("Type1","Type2","Type2","Type1")
>status<-c("Poor","Improved","Excellent","Poor")
>patientData<-data.frame(patientID,age,diabetes,status)
>patientData
  patientID age diabetes status
1        1   25   Type1  Poor
2        2   34   Type2  Improved
3        3   28   Type2  Excellent
4        4   52   Type1  Poor
第二，从外部文件读取：（首先一定要设置好工作目录）
>NCBIdata<-read.table("NCBI_data.txt",header=T)(#如果元数据列与列之间不是空格，要加上sep<-",")
>NCBIdata
   Year  BasePairs  Entries
1  1982  680338     606
2  1983  2274029    2427
3  1984  3689752    4393
4  1985  5204420    5700
5  1986  9615371    9978
6  1987  16752872   15465
7  1988  24690876   21248
8  1989  37183950   31229
9  1990  51306092   41057
10 1991  77337678   58952
"[]"操作符提取元素：
>NCBIdata[1,2]
>NCBIdata[2]
>NCBIdata[1:2,2]
试试负数？
使用名字属性提取：
>NCBIdata$Year
按照条件提取元素：
>NCBIdata[NCBIdata$Year>1990,]
>NCBIdata[NCBIdata$Year==1990,](一个=是赋值，在这里是判断条件，要用两个==)
>NCBIdata[NCBIdata$Year>1990&NCBIdata$Entries>30,]
>NCBIdata[NCBIdata$Year>1990,2]
>NCBIdata[NCBIdata$Year>1990,1:2]
使用名字属性提取：
>NCBIdata[,c("Year","Entries")]
添加新的列或新的行：
>patientData<-read.table("patient_data.txt",header=T)
>patientData
  patientID age diabetes status
1        1   25   Type1   Poor
2        2   34   Type2   Improved
3        3   28   Type2   Excellent
4        4   52   Type1   Poor
>patientData$BMI<-c(1.5,1.6,1.7,1.8)
>patientData
 patientID age diabetes status        BMI
1        1   25   Type1   Poor         1.5
2        2   34   Type2   Improved     1.6
3        3   28   Type2   Excellent    1.7
4        4   52   Type1   Poor         1.8
> patientData[5,]<-c(1,29,"Type2","Poor",0.9)
> patientData
patientID age diabetes status        BMI
1        1   25   Type1   Poor         1.5
2        2   34   Type2   Improved     1.6
3        3   28   Type2   Excellent    1.7
4        4   52   Type1   Poor         1.8
5        1   29   Type2   Poor         0.9
使用rbind(),cbind()添加：
>np<-c(1,29,"Type2","Poor",0.9)
>rbind(patientData,np)

>np<-data.frame(patientID=1,age=29,diabetes="Type2",status="Poor",BMI=0.9)
>rbind(patientData.np)

index<-c(1,2,3,4,5,6,7,8,9)
cbind(patientData,index)
通过公有列合并数据：merge()
>patientID<-c(1,4,3,2)
>blood<-c(125,134,128,152)
>bloodData<-data.frame(patientID,blood)
>bloodData
  patientID   blood
1       1       125
2       4       134
3       3       128
4       2       152
>merge(bloodData,patientDate,by.x="patientID",by.y="patientID")
patientID blood age diabetes status BMI
1 1 125 25 Type1 Poor 1.5
2 1 125 29 Type2 Poor 0.9
3 1 125 29 Type2 Poor 0.9
4 2 134 34 Type2 Improved 1.6
5 3 128 28 Type1 Excellent 1.7
6 4 152 52 Type1 Poor 1.8
(6)列表（List）:最复杂的R数据类型，可包含任何类型的对象。
第一，用函数list()创建列表：
>rec<-list(name=LiMing",age=18,scores=c(85,76,90))
>rec
$name
[1]Liming
$age
[1]18
$scores
[1]85 76 90
第二，字符数据的操作：
字符合并：
>paste("abc","bc")
[1]"abc bc"
>paste("abc","bc","sep="")
[1]"abcbc"
字符取长度：
>nchar("abcccc")
[1]6
字符取子集：
>substr("abcdef",2,3)
[1]"bc"
>substring("abcdef",3)
[1]"cdef"
字符分离：
>strsplit("2014-05-12","-")
[1]"2014""05""12"
> strsplit(c("2014-05-12","2014-05-13"), "-")
[[1]]
[1] "2014" "05" "12"
[[2]]
[1] "2014" "05" "13"
 数据对象操作的实用函数
 length(): 显示数据对象中元素的数量
 dim(): 显示数据对象的维度
 str(): 显示数据对象的结构
 class(): 显示对象的类或类型
 names(): 显示对象中成分的名称
 head(): 列出对象的开始部分
 tail(): 列出对象的最后部分
 rm(): 删除对象
 is.na(): 判断是否是空数据
第二课 R的编程基础
函数实例
>data2mat<-function(data=data#指定未知数){
>if (any(colnames(data)=="abundance"#定义未知数不符合的条件))
>stop("########"#停止命令的提示)
>
>
>#可以有连续多个if条件
>datal<-data[,-col]
>abundance<-as.numeric(data,[col])
>result<-data.frame(rep(NA,sum(abundance)))
>colname(result<-"plots")
>for(i in 1:(col(data)-1))
{
>result[,i]<-rep(as.character(data[,i]),abundace)
}
>result<-table(result)
>return(result)
}
以下均为示例：
问题:输入直角三角形的两个边长，求其斜边长。
>rcal<-function(x,y){
>if(x<=0||y<=0){
>stop("x and y should great than 0")
}
>z<-x^2+y^2
>result<-sqrt(z)
>return(result)
}
>recal(3,4)
问题:使用循环生成包含10个元素的斐波那契数列。
F0=0
F1=1
Fn=Fn-1+Fn-2(n≥2)
>f<-c(0,1)
>for(n in 3:10){
>f[n]=f[n-1]+f[n-2]
}
>f
问题:使用循环生成包含10个元素的斐波那契数列。
F0=0
F1=1
Fn=Fn-1+Fn-2(n≥2)
 要求：
x必须大于等于0，否则需要提示出错“ x must great than 0”
x不能大于999，否则提示出错“ x must less than 999”
不要求返回整个数列
>getF<-function(x){
>if(x<0),stop("x must great than 0")
>if(x>999),stop("x must less than 999")
>f<-c(0,1)
>if(x>2){
>for(i in 3:x){
>f[i]=f[i-1]+f[i-2]
}
}
>return(f[x])
}
>getF(-1)