> Netty版本: 4.1

## 一. 解码器

### 1. ByteToMessageDecoder抽象解码器

用户自定义解码器继承 ByteToMessageDecoder，只需要实现 decode 抽象方法即可完成 ByteBuf 到 POJO 对象的编码。

ByteToMessageDecoder 并没有考虑 TCP 粘包和拆包等场景，用户自定义解码器需要自己处理"读半包"问题。因此在实际运用中，通常将 LengthFieldBasedFrameDecoder 和 ByteToMessageDecoder 组合使用，前者负责将网络读取的数据包解码为整包消息，后者负责将整包消息解码为最终的业务对象。



ByteToMessageDecoder 的常用子类有：

- LineBasedFrameDecoder：以回车换行符作为消息结尾标识
- DelimiterBasedFrameDecoder：以指定分隔符作为消息结尾标识
- FixedLengthFrameDecoder：按照指定长度进行解码
- LengthFieldBasedFrameDecoder：通过识别协议头/消息头中的长度属性来进行解码



常用文本解码器搭配：

- LineBasedFrameDecoder 和 StringDecoder

- DelimiterBasedFrameDecoder 和 StringDecoder
- FixedLengthFrameDecoder 和 StringDecoder
- LengthFieldBasedFrameDecoder 和 StringDecoder



## 二. 编码器

### 1. writeAndFlush

```java
//DefaultChannelPipeline
@Override
public final ChannelFuture writeAndFlush(Object msg) {
  return tail.writeAndFlush(msg);
}
```

`writeAndFlush`方法 从 `pipeline` 尾部开始传播。



### 2. MessageToByteEncoder抽象编码器

`MessageToByteEncoder`定义了编码器的骨架方法，具体编码逻辑交给子类实现。



编码器同样也是Handler，将写出的数据进行截取处理。写数据的时候会传递write事件，传递过程中会调用Handler的write方法，所以编码器可以重写write方法，将数据编码成二进制字节流再传递write事件。



## 三. 自定义解码器

### 1. MessageToMessageDecoder

MessageToMessageDecoder 实际上是 Netty 的二次解码器，它的职责是将一个对象二次解码为其他对象。



为什么称它为二次解码器呢？从 SocketChannel 读取的 TCP 数据报是 ByteBuf ，实际就是字节数组。首先需要将 ByteBuf 缓冲区中的数据报读取出来，并将其解码为 Java 对象；然后根据某些规则对 Java 对象做二次解码，将其解码为另一个 Java 对象。MessageToMessageDecoder 在  ByteToMessageDecoder 之后，所以称之为二次解码器。



例如 HTTP + XML 协议栈，第一次解码往往是将字节数组解码成 HttpRequest 对象，然后对 HttpRequest 消息中的消息体字符串进行二次解码，将 XML 格式的字符串解码为 POJO 对象。



### 2. MessageToMessageEncoder

将一个对象编码成另一个对象，以 HTTP + XML 协议为例，它的一种实现方式是：先将 POJO 对象编码成 XML 字符串，再将字符串编码为 HTTP 请求或者应答消息。



### 3. ObjectEncoder 序列化编码器

ObjectEncoder 是 Java 序列化编码器，它负责将实现 Serializable 接口的对象序列化为 byte[]，然后写入 ByteBuf 用于消息的跨网络传输。继承自MessageToByteEncoder，作用是将对象编码为 ByteBuf。



### 4. LengthFieldPrepender 通用编码器

如果协议中的第一个属性为长度属性，它可以计算当前待发送消息的二进制长度，将该长度添加到 ByteBuf 的缓冲区头中。通过 LengthFieldPrepender 可以将待发送消息的长度写入 ByteBuf 的前 2 字节，编码后的消息组成为 长度属性 + 原消息的格式。