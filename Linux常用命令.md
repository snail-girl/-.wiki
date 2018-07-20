1. 命令格式：命令  -选项  参数
   如：ls  -la  /usr
   ls：显示文件和目录列表(list)
   常用参数：
   -l		(long)
   -a	        (all)注意隐藏文件、特殊目录.和..   
   -t		(time)
2. 内部命令：属于Shell解析器的一部分
   cd 切换目录（change directory）
   pwd 显示当前工作目录（print working directory）
   help 帮助
3. 外部命令：独立于Shell解析器之外的文件程序
   ls 显示文件和目录列表（list）
   mkdir 创建目录（make directoriy）
   cp 复制文件或目录（copy）
4. 查看帮助文档
   内部命令：help + 命令（help cd）
   外部命令：man + 命令（man ls）
5. 操作文件或目录常用命令
   pwd 显示当前工作目录（print working directory）
   touch 创建空文件				                    
   mkdir 创建目录（make directoriy） mkdir lol
   -p 父目录不存在情况下先生成父目录 （parents） -p usr/games/lol            
   cp 复制文件或目录（copy） cp a.txt /usr/games/lol/b.txt 将a.txt拷贝到lol文件夹下并改名为b.txt
   -r 递归处理，将指定目录下的文件与子目录一并拷贝（recursive）     
   mv 移动文件或目录、文件或目录改名（move）mv a.txt aa.txt 将a.txt名字改为aa.txt
   rm 删除文件（remove）  rm a.txt 删除文件
   -r 同时删除该目录下的所有文件（recursive）  rm -r lol 删除目录
   -f 强制删除文件或目录（force）
   rmdir 删除空目录（remove directoriy）
   cat显示文本文件内容 （catenate）
   more、less 分页显示文本文件内容
   head、tail查看文本中开头或结尾部分的内容
   haed  -n  5  a.log 查看a.log文件的前5行
   tail  -F b.log 循环读取（fellow）
   vi a.txt 进入a.txt  按i编辑内容  esc退出编辑  ：wq退出并保存
   






