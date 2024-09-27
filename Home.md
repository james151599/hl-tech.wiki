# 基础知识
1. [原码反码补码](#原码反码补码)
2. [运算符表达式](#运算符表达式)
3. [类接口](#类接口)
4. [散列码equals](#散列码equals)
5. [数组集合](#数组集合)
6. [泛型](#泛型)
7. [虚拟机](#虚拟机)

### 源码反码补码
原码：能够直接显示数值的大小状况。结构为符号位+数值部分。符号位0代表正，1代表负<br>
反码：是一个过渡码，在求补码转换过程中要用到。其规则是正数反码等于原码，负数反码是符号位不变其它位取反<br>
补码：计算机中数值都是以补码的形式进行计算的，它有效解决负数加法问题使符号位直接参与运算<br>
已知一个数的补码，求原码的操作就是对该补码再求补码<br>
二进制下有多少位数参加运算，模就是在1的后面加上多少个0<br>
负数的补码等于模减去该数的绝对值<br>
八位二进制只能表示0到127和-0到-127。-0用作-128的补码<br>
补码解决了+0、-0问题，补码10000001并不是最小将10000000表示为-128

<img src="https://user-images.githubusercontent.com/46298170/204432834-afa476a2-fbc1-4a34-9083-4c002310b9c6.png" width="75%" height="75%"/>

### 运算符表达式
数值在 -128 至 127 之间时会直接使用缓存中的对象，整型包装类对象之间比较用Objects.equals<br>
自动装箱都是通过包装类的valueOf()方法实现，自动拆箱都是通过包装类对象的xxxValue()实现<br>
BigDecimal比较大小用compareTo，使用BigDecimal.valueOf(val)，divide设置精确的小数点divide(xxxxx,2)<br>
```java
NumberFormat currency = NumberFormat.getCurrencyInstance();
NumberFormat percent = NumberFormat.getPercentInstance();
percent.setMaximumFractionDigits(3);

BigDecimal loanAmount = new BigDecimal(Double.toString(15000.48D));
BigDecimal interestRate = new BigDecimal("0.008");
BigDecimal interest = loanAmount.multiply(interestRate);

System.out.println("贷款金额:\t" + currency.format(loanAmount));
System.out.println("利率:\t" + percent.format(interestRate));
System.out.println("利息:\t" + currency.format(interest));
```
&&比||优先级高<br>
finally不能修改try保存的变量的值和引用，但能改变引用对象的属性值<br>
switch支持基本数值，包装数值，枚举，字符串<br>
在循环和多个表达式中 + 拼接语句会频繁创建StringBuilder，而StringBuilder的toString()方法是返回new String新的字符串对象<br>
在单个表达式中可以用 + 拼接语句编译器会做优化<br>
Class var = null; var instanceof Class == false<br>
字符串底层是char[]有长度限制：常量池中不能超过65535，javac执行过程中控制了最大值为65534，运行期长度不能超过int的范围<br>
https://luban.coderead.cn/index.html<br>
以下都只代表匹配一个字符<br>
\w 字母，数字，下划线<br>
\d 数字<br>
\s 空白，制表符，换行<br>
. 任意字符，不包含换行\n

\D 非数字<br>
\W 非单词<br>
\S 非空白

[ ] 自定义范围   [ab]等同于a|b<br>
[.*|^] 直接用特殊字符代表点号，星号，竖杠，尖号本身。恢复原有功能需要转义`[\.\*\|\^]`<br>
{ } 逻辑匹配个数   *等同于{0,}   +等同于{1,}   ?等同于{0,1}<br>
( ) 子表达式作为整体

最小化匹配，?写在量词后面&ensp;&ensp;&ensp;*&ensp;&ensp;&ensp;+&ensp;&ensp;&ensp;{8}<br>
例：`<span>hello123</span> <span>hello123</span>`<br>
`<span>.*?</span>匹配第一组`

### 类接口
一个对象变量可以指示多种实际类型的现象称为多态，在运行时能够自动选择调用哪个方法的现象称为动态绑定<br>
最常见的多态就是将子类实例传给父类引用变量，运行时调用父类方法时通过传入的子类决定具体的内部结构或行为<br>
编译器只允许调用在类中声明的方法，调用的方法依赖于变量的实际实例类型<br>
覆盖方法的返回类型是被覆盖方法的返回类型或其子类型，抛出的异常是被覆盖方法的返回类型或其子类型<br>
依赖uses-a聚合has-a继承is-a<br>
this, super表示隐式参数，this是一个指向本对象的指针，super是一个Java关键字，this() 或super() 为构造函数中的第一条语句<br>
父类静态元素按定义顺序 -> 子类静态元素按定义顺序 -> 父类动态元素按定义顺序 -> 父类构造器 -> 子类动态元素按定义顺序 -> 子类构造器<br>
extends的根本原因是因为要复用，implements的根本原因是需要定义一个标准<br>
不需要被继承的类用final修饰<br>
使用多个小的专门的接口，通过接口多继承来实现需求<br>
接口的字段默认都是 static 和 final 的，Java8接口引入默认方法和静态方法<br>
接口的默认方法可以被接口的实现类重写，但接口的静态方法不能，接口的静态方法通过 接口名.静态方法名 调用，默认方法优先于抽象方法<br>
行为模型应该总是通过接口而不是抽象类定义，所以通常是优先选用接口，尽量少用抽象类<br>
选择抽象类的时候通常是需要定义子类的行为又要为子类提供通用的功能<br>
子类拥有父类非 private 的属性和方法<br>
子类定义equals要先调用父类的equals，定义hashCode要加上super.hashCode()<br>
JVM加载一个类会给这个类创建一个instanceKlass保存在元空间，使用new创建一个实例会创建一个instanceOopDesc

<img src="https://user-images.githubusercontent.com/46298170/204470382-97268026-c3d6-49de-8660-05dd1d584f9c.png" width="75%" height="75%"/>

成员内部类的实例总有一个隐式引用指向创建它的外部类实例(编译器修改内部类构造器传入this引用) OuterClass.this<br>
成员内部类不能定义静态域和静态方法，因为外部类没有实例化成员内部类没有被加载，可以定义final常量<br>
定义在实例方法中的局部内部类可以访问外部类的所有变量和方法，定义在静态方法中的局部内部类只能访问外部类的静态变量和静态方法<br>
静态内部类可以有静态域和静态方法，能访问外部类所有的静态内容，不可以访问外部类的非静态内容<br>
匿名内部类访问的局部变量必须是final保障变量值的一致性，局部变量在方法执行结束后就被销毁，final局部变量通过匿名内部类的构造器传入作为其成员变量<br>
"双花括号初始化": new ArrayList<String>(){{add("aaa");add("bbb");}}; 内层括号里是一个构造块，匿名类扩展了原ArrayList

### 散列码equals
散列码是一个整数用来确定对象在散列表中的索引位置，散列表存储的是键值对<br>
需要对数组的长度取模运算得到索引，把散列值和数组长度-1做一个"与&"操作，位运算比取余%运算要快<br>
字符串的hashCode是由内容导出的<br>
HashSet先比较hashCode再调用equals方法来提高速度<br>
identityHashCode返回对象物理内存地址产生的hash值，不管是否重写了hashCode方法<br>
重写equals方法时必须重写hashcode，保证equals方法相等hashcode也相等<br>
hash冲突是指两个对象的hashCode相等但equals不相等

### 数组集合
line.split("\t",7);数组末尾有多个\t指定划分后的数组大小<br>
Arrays.copyOf拷贝数组，增加数组的大小<br>
数组的公共clone方法创建一个新的数组，是浅拷贝<br>
集合的 toArray(T[] array) 传入的是类型相同长度为0的空数组性能最好 list.toArray(new String[0]);<br>
LinkedHashSet保证元素添加的顺序，TreeSet保证元素自然的顺序(升序排列)<br>
HashMap在计算元素要存放在数组中的index的时候用位运算代替了取模运算，要求HashMap的容量一定要是2的幂，不然会造成空间浪费<br>
Arrays.asList是一个Arrays的内部类一个视图List对它进行增删操作会报错，new ArrayList<>(Arrays.asList("1", "2", "3"));变成真正ArrayList<br>
java.util包下的集合类都是快速失败的，不能多线程并发修改（迭代过程中被修改）<br>
java.util.concurrent包下的容器都是安全失败的，对原集合的拷贝进行操作，能多线程并发修改<br>
操作线程不安全的集合时modCount和expectedModCount不同会抛出并发修改异常CME<br>
modCount是AbstractList和HashMap的属性，expectedModCount是AbstractList$Itr和HashMap$HashIterator的属性<br>
Optional类是一个可以为null的容器对象<br>
Optional.empty() 返回一个Optional容器对象而不是null<br>
Optional.ofNullable(T value) 创建一个Optional对象，value为空时返回Optional.empty()<br>
Optional.of(对象).orElseGet(Supplier<? extends T> other) 取不到值时返回指定的默认值<br>
Optional.of(对象).ifPresent(Consumer<? super T> consumer) 判断Optional中是否有值，有值则执行consumer<br>
对Stream的任何修改都不会修改背后的数据源（除引用对象数据），一旦对Stream执行了终止操作(如收集结果、遍历元素)就会被关闭无法再使用<br>
parallelStream是并行流，内部以多线程并行执行的方式对流进行操作，流中的数据处理没有顺序要求<br>
filter：用于过滤出符合条件的元素<br>
distinct：用于去重<br>
limit：用于返回前n个元素<br>
skip：用于扔掉前n个元素<br>
map：用于对流中的每个元素进行映射转换，然后再形成新的流<br>
flatMap：用于将每个元素映射为一个流并将所有流连接成一个流，多用在解决嵌套集合的情况
reduce：把一个流缩减成一个值，如对集合求和、求乘积<br>
sorted：用于自然顺序排序<br>
peek：用于debug调试流中间结果，只能修改引用类型字段的值，返回原始流<br>
forEach：用于遍历，会中断流操作<br>
```.stream().filter(ci -> !("航空运费".equals(ci.getExpenseItemName()))).map(WaybillDataVO.CostInfo::getAmount).reduce(BigDecimal::add);```

### 泛型
`<?>是无界通配符，即类型不确定，任意类型`<br>
`<? extends T>是上边界通配符，即?是继承自T的任意子类型，遵守只读不写`<br>
`<? super T>是下边界通配符，即?是T的任意父类型，遵守只写不读`<br>
`<E extends Comparable<E>>含义是泛型E必须是Comparable或其子类/实现类，因为比较元素是同类型所以Comparable泛型也是E`<br>
如果参数泛型类即要读也要写就不推荐使用通配符，使用正常的泛型即可，如果参数泛型类只读或只写就可以根据原则采用对应的上下边界

### 虚拟机
执行一个java程序其实是执行的一个java虚拟机进程<br>
类型的加载，链接与初始化过程都是在程序运行期间完成的<br>
加载：查找并加载类的二进制数据<br>
链接：(验证)确保二进制数据的正确性，(准备)为类的非final静态变量分配内存并赋予默认值，(解析)把符号引用转换成直接引用[动态链接]<br>
初始化：为类的非final静态变量赋予设置的初始值(按从上到下的顺序)<br>
使用类<br>
卸载类

第一次主动使用类和接口，它们才被初始化仅1次(被动使用不初始化但可能会加载及链接)<br>
主动使用：创建类的实例，访问或赋值类或接口的静态变量(getstatic, putstatic)，调用类的静态方法(invokestatic)<br>
反射(Class.forName("com.test.Test"))，初始化一个类的子类，包含main方法的启动类，MethodHandle动态语言<br>
接口初始化时并不会先初始化它的父接口<br>
类初始化时并不会先初始化它所实现的接口

类加载的最终产品是内存中的Class对象，其封装了类在方法区内的数据结构并提供访问接口<br>
虚拟机自带的类加载器所加载的类不会被卸载，用户自定义的类加载器所加载的类可以被卸载<br>
扩展类加载器要从jar包加载.class文件，其他类加载器直接加载.class文件

元空间使用的是直接内存并不是虚拟机运行时数据区的一部分<br>
堆的物理地址分配是不连续的性能较慢；栈的物理地址分配是连续的性能相对较快<br>
可达性分析通过GC Root对象为起点向下搜索<br>
软引用：垃圾回收时内存空间不足就会回收<br>
弱引用：垃圾回收时直接回收<br>
标记清除算法：效率较低并且会产生大量不连续的空间碎片<br>
复制清除算法：简单高效但半区复制浪费空间<br>
标记整理算法：标记后向一端移动，然后清理掉边界之外<br>
分类收集算法：新生代使用复制清除算法，老年代使用标记整理算法<br>
内存泄露是指分配的内存没有被释放导致这部分内存不可用