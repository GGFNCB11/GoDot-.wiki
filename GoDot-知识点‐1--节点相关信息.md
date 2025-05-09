func _ready() -> void:
	#修改显示文字
	$".".text = "未来你好"  
	#1.文字色彩预设 CanvasItem（画布）- 左边检查器visibility（可见性）-modulate（调节）
	#2.modulat-立绘和UI颜色	Color.GREEN 颜色 绿色
	$".".modulate = Color.GREEN  	
	
	
	#1.接下来让我们运行过程中 按下空格键位 字体变成 红色，因此我们需要设置一个输入映射
	#2. 项目 输入 映射 添加 空格 映射
	#3.我们创建一个函数func _input(event: InputEvent) -> void:
	#4.它不是在游戏开始时调用的，而是在每次游戏接受所有输入的时候调用的
	#5.例如当我们按下按钮 event 包含了触发函数信息：他是鼠标移动或者按键操作？我们需要检查输入事件是否是我们需要的操作
func _input(event: InputEvent) -> void:
	#检查 event 所有输入里is_action_pressed 按下了my_action
	if event.is_action_pressed("my_action"):
		#if条件成立 修改文字内容
		$".".text = "我就是未来"
		#if条件成立 修改文字颜色
		$".".modulate = Color.BLACK
	#检查 event 所有输入释放 抬起键位时is_action_released my_action
	if event.is_action_released("my_action"):
		#if条件成立 修改文字内容
		$".".text = "未来你好"  
		#if条件成立 修改文字颜色
		$".".modulate = Color.GREEN  	
