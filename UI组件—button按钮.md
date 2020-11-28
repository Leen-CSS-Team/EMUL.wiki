在EMUL中，button按钮的样式也算丰富：

- #### 小型实心按钮

![](https://coding-pages-bucket-126277-7922605-6465-394446-1304367309.cos-website.ap-hongkong.myqcloud.com//EMUL-docs-img/4.png)

实现代码如下：

```html
<button class="button-red-small">测试文字</button>
<button class="button-yellow-small">测试文字</button>
<!--这个br是无关紧要，为了格式好看-->
<br />
<button class="button-blue-small">测试文字</button>
<button class="button-green-small">测试文字</button>
```

其中<kbd>button class=""</kbd>后中的<kbd>red，yellow</kbd>等就是控制颜色的，目前EMUL拥有红、黄、蓝、绿四种颜色。

后面的<kbd>small</kbd>是控制大小的，相比<kbd>small</kbd>，还有<kbd>large</kbd>，为大按钮。

- #### 大型实心按钮

![](https://coding-pages-bucket-126277-7922605-6465-394446-1304367309.cos-website.ap-hongkong.myqcloud.com/EMUL-docs-img/5.png)

大型实心按钮的实现和小型按钮的实现基本一致，只需要将<kbd>small</kbd>改为<kbd>large</kbd>，如下：

```html
<button class="button-red-large">测试文字</button>
<button class="button-yellow-large">测试文字</button><br />
<button class="button-blue-large">测试文字</button>
<button class="button-green-large">测试文字</button>
```

- #### 小型空心按钮

除了实心按钮，我们还有空心按钮

![](https://coding-pages-bucket-126277-7922605-6465-394446-1304367309.cos-website.ap-hongkong.myqcloud.com/EMUL-docs-img/6.png)

```html
<button class="button-red-small-hollow">测试文字</button>
<button class="button-yellow-small-hollow">测试文字</button><br />
<button class="button-blue-small-hollow">测试文字</button>
<button class="button-green-small-hollow">测试文字</button>
```

空心按钮的实现方式十分简单，只要在后面加上<kbd>hollow</kbd>即可

- #### 大型空心按钮

![](https://coding-pages-bucket-126277-7922605-6465-394446-1304367309.cos-website.ap-hongkong.myqcloud.com/EMUL-docs-img/7.png)

```html
<button class="button-red-large-hollow">测试文字</button>
<button class="button-yellow-large-hollow">测试文字</button><br />
<button class="button-blue-large-hollow">测试文字</button>
<button class="button-green-large-hollow">测试文字</button>
```