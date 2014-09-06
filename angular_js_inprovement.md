angularjs优化建议
================================

angularjs在面对大型项目的时候，性能方面的挑战是一个不得不去面对的难题，特别是对于ng-repeat这种directive,每一个元素的出现会导致(6+1)次的watch，使得元素数量超过100后，在手机应用端就开始逐步暴露问题了。针对一系列这样的问题，阅读了一些优化资料进行归纳总结如下：


1、有选择的使用Bindonce
--------------------

通常我们会使用ng-repeat来渲染数组型数据，但对于那些静态的、不会发生变动的数据，ng-repeat的方式会导致无谓的数据绑定，这种情况下我们可以使用Bindonce

参见：https://github.com/Pasvaz/bindonce

2、延迟$digest过程
--------------------

对于可能的频繁$digest过程，想办法降低$digest的频率，过高的$digest频率用户并不一定能够感知。例如，游戏中可能每秒接受到数十次服务器消息，可以将这些消息的渲染过程进行累积，每500毫秒渲染一次

3、将filter过程从页面端移至controller或service

出现在Dom中的filter在渲染过程中会至少被调用2次，将其移至service或controller，而且使用$filter移植的过程也非常简单。

对于filter条件易变的情况，可以采用缓存的方式而非每次$filter。比如点单宝(http://www.diandanbao.com) 里面的产品分类，用户极易在不同的产品分类切换，可以采用缓存每个分类下的产品，而不是使用filter

4、不要在dom中使用方法调用

在dom中出现的方法调用会在每个$digest过程中都被调用一次，明显的降低性能。例如：

    <li ng-repeat="item in filteredItems()"> //错误
    <li ng-repeat="item in items"> //正确

5、对于一些显示概率不高的信息，请使用ng-if取代ng-show

ng-show的优势是由ng-hide与ng-show进行批量切换时相对ng-if成本小，可是在渲染ng-repeat时还是要渲染所有元素的，所以初次渲染时ng-if可以避免渲染无谓的元素，但在状态切换成显示时，ng-if则要做更多的创建和销毁工作。所以根据自己的实际情况进行选择。

6、对于变化差异性不大的list,使用ng-show代替filter

对于filter后变化差异不大且元素较多的list，由于过滤后元素的数量没有太大的变化，采用filter的话因为要重复构建和销毁元素，渲染的过程反而会降低性能，如果用ng-show，则可避免这种渲染的代价。

7、延迟输入过滤

对于在angularjs中如果使用filter的搜索方式，用户的任何输入变化都会引起filter的运行，所以可以采用延后filter或者等待用户确定后再执行filter过程。