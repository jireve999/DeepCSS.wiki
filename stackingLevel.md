stackingLevel
http://ubuntu.airdream/Magic-Point/DeepCSS/uploads/af413e5776e2c5baa004ba11f999acaa/stackingLevel.png
the background and borders of the element forming the stacking context.(形成堆叠上下文环境的元素的背景与边框)
the child stacking contexts with negative stack levels (most negative first).(拥有负 z-index 的子堆叠上下文元素 （负的越高越堆叠层级越低）)
the in-flow, non-inline-level, non-positioned descendants.(正常流式布局，非 inline-block，无 position 定位（static除外）的子元素)
the non-positioned floats.(无 position 定位（static除外）的 float 浮动元素)
the in-flow, inline-level, non-positioned descendants, including inline tables and inline blocks.(正常流式布局， inline-block元素，无 position 定位（static除外）的子元素（包括 display:table 和 display:inline ）)
the child stacking contexts with stack level 0 and the positioned descendants with stack level 0.(拥有 z-index:0 的子堆叠上下文元素)
the child stacking contexts with positive stack levels (least positive first).(拥有正 z-index: 的子堆叠上下文元素（正的越低越堆叠层级越低）)
如何触发一个元素形成 堆叠上下文 ？方法如下，摘自 MDN：

根元素 (HTML),
z-index 值不为 "auto"的 绝对/相对定位，
一个 z-index 值不为 "auto"的 flex 项目 (flex item)，即：父元素 display: flex|inline-flex，
opacity 属性值小于 1 的元素（参考 the specification for opacity），
transform 属性值不为 "none"的元素，
mix-blend-mode 属性值不为 "normal"的元素，
filter值不为“none”的元素，
perspective值不为“none”的元素，
isolation 属性被设置为 "isolate"的元素，
position: fixed
在 will-change 中指定了任意 CSS 属性，即便你没有直接指定这些属性的值
-webkit-overflow-scrolling 属性被设置 "touch"的元素