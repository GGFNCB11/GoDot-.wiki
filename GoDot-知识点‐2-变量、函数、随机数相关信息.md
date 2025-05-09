extends Node

#变量是一个容器  
`var hp = 100`

#通常我们会定义一个常量  常量我们可以调用它却不能改变他    

    const Changliang = 100 
    func _input(event: InputEvent) -> void :
	  #每次按下my_action hp减少 20 并打印
	  if event.is_action_pressed("my_action"):  
		   hp -= 20  
		   print(hp)    
		
#if语句是我们逻辑的粘合器   
#GD Script 变量是声明如果你没有声明变量类型 第二次给变量赋予同类型的值 会改变变量的类型  
#另外缩进很重要  
    
      func _ready() -> void:  
	     pass  
	     var b21 = true  
	     b21 = 1000  
	     print(b21)  

#GD Script 变量通常有四种类型  int bool float string  
#所有类型转换为字符串 可以用str 
 
	var b21 = 1000  
	var 22 = "你好“  +  Str(b21)  

#float 浮点类型 转换为 int 整数类型不会进行四舍五入 使用函数 int(浮点数变量)  

	var b31 = 2.99   
	var b41 = int(b31)  
	print(b41)  结果为 2  


#GD script 中常见的数据结构是 Vector2 和 Vector3  
#Vector2储存两个浮点数 X ，Y  
#Vector32储存三个浮点数 X ，Y，Z  

    var vec2 = Vector2(0.0,0.0)  
    var vec3 = Vector3(0.0,0.0,0.0)   
  
#这些常用于位置，我们创建一个名为坐标的变量 
 
    var position = Vector3(3,-10,5)  

#然后修改其中的X值  

    position.x =200  

#然后打印   

    print(position) 结果是 （200，-10，5）  

#默认情况下	不声明变量类型 是动态变量 当然他也更容易出现错误，并且它的性能低于静态类型变量  

#var damage : = 15  动态变量会根据整数赋值变成 整数变量 这也意味着我们不能在改变变量类型  

#例如 damage : = ”修改“  这样会报错   
#注意动态变量 和 静态变量主要是赋值时候  加不加 ： 冒号  
#如果我们需要一个不能改变的数 通常我们会定义一个常量  常量我们可以调用它却不能改变他  

#例如 const Changliang = 100  

#如果我们尝试改变它 就会报错  

#函数：  
	#函数是编程的基础，他们允许您将代码捆绑在可以重复使用的小包 例如内置的 _ready函数  
	#或者_input 函数 注意他们_小下划线   
	#这是为了表明他们不是由我们激活调用的，而是引擎本身激活调用的  
	#让我们制作一个函数 实际一点一也不难  

    func	Mingcheng （）  	  
	我们可以向上跳跃  
	我们可以播放音乐  
	我们可以添加向上的力 等等等等  
	现在我们打印一个字 print("JUMP")    
	#但目前没有任何的东西能触发 或者调用 我们创建的函数  
	#我们可以用系统自带的函数来调用这个函数 比如 用_input 我们设置每次按下空格就来调用 Mingcheng函数  

    func _input(event: InputEvent) -> void:  
	    if event.is_action_pressed("my_action"):  
	       Mingcheng()  

#如果我们按下空格键就会执行_input 函数里面的内容 来调用 我们创建的函数 Mingcheng  
#现在我们只是 调用Mingcheng 做一些事情，实际上自建函数还可以有输入和输出  
#函数就像是一个做饭的加工机器 输入就是我们把肉或者蔬菜放进去 输出就是经过机器的加工做好的饭  
#在代码中我们将函数的输入 称之为 参数 。我们将输出称之为 返回值  
#因此 让我们创建将两个数字相加的函数 func add()  
	
    func _ready() -> void:
	  add(1,2)  
    func add(num1,num2):  
	  var result  = num1 + num2  
	  prin(result) 
 
#当_ready函数运行时调用我们创建的 add函数 并且参数为 1,2 那末add函数运行 把1和2相加后赋予给了result然后打印result结果为3  
#当前函数并不返回结果只是打印结果 例如一个计算机 我们给他值他就会做加法运算  
#同时意味虽然我们在_ready中调用了该函数却并没有返回计算记过  
#为了返回结果我们改变代码print 为 return  

    func _ready() -> void:  
	    var Jieshou = add(1,2)  

    func add(num1,num2):  
	    var result  = num1 + num2  
	    return result  

#运行自动调用 _ready() 函数 _ready 调用add函数 add函数计算然后返回结果result 赋值给 Jieshou  
#就像声明变量时一样，我们也可以	定义函数的参数和返回值的类型以明确函数确实用来处理数字的  

    func _ready() -> void:
	    var Jieshou = add(1,2)

    func add(num1:int,num2:int)-> int :  #num1:int 指定参数类型int整数  -> int 表示返回值类型 int  
	    var result  = num1 + num2
	    return result

#随机数：  
#获取随机数非常简单 randf() 给出0-1之间的随机数它非常适合为代码分配概率  
#假设我们正在决定给予什么战力品给玩家，我们想让战利品更稀有  
#在这种情况下我们可以创建一个变量将其设置为等于 randf()  

    func _ready() -> void:
	    var roll = randf()
	    if roll <= 0.8 :	#判断roll是否有0.8以上 ，我们有八成的概率 给玩家分配一个常见的物品
		    print("普通物品")
	    else:
		    print("稀有物品")  我们有20的概率打印稀有物品

#如果我们运行游戏大概率打印一个普通物品，运行多次 我们最终会得到稀有物品的打印  
#同时我们可以使用 randf_range() 和 randi_range() 来得到一个指定区域内的随机整数或小数  
#比如说给一个角色生成它的随机身高 我们可以用  

    func ready() -> void:
        var ShenGao = randi_range(140,210)#身高随机最小值 140 最大值210
        print("当前身高为" + str(ShenGao)
	
	

