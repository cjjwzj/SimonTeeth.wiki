# 可靠写入

可靠的写入允许检查传输的值并原子执行一个或多个传输的消息.
在[BLE 部分可以找到对可靠写入程序的很好的解释Mozillas Boot 2 Gecko 项目文档](https://wiki.mozilla.org/B2G/Bluetooth/WebBluetooth-v2/BluetoothGatt).尽管它是针对 JavaScript 的但对 `beginReliableWrite()` 的描述对于理解过程非常有帮助.
一旦启动了可靠的写入事务，所有调用`feature.writeValue()` 被发送到远程设备验证并排队等待原子执行.一个承诺携带写入的值被返回以响应每个`feature.writeValue()` 调用和应用程序负责用于验证该值是否已准确传输并且所有特征都已排队验证，`executeReliableWrite()` 将执行所有写入.
如果一个特征未正确写入，调用 `abortReliableWrite()` 将取消当前事务而不在远程LE设备上提交任何值.


你开始可靠的写入，

```kotlin
gatt.beginReliableWrite();
```

设置特性的值并写入.

```kotlin
characteristic.setValue(value);
gatt.writeCharacteristic(characteristic);
```

`writeCharacteristic()` 调用将触发其正常"回调.参数`characteristic` 包含实际的、可验证的写入值:

```kotlin
@Override
public void onCharacteristicWrite(BluetoothGatt gatt,
                BluetoothGattCharacteristic characteristic, 
                int status) {
    ...

    if(characteristic.getValue() != value) { 
        gatt.abortReliableWrite();
    } else {
        gatt.executeReliableWrite();
    }

    ...
}
```

执行可靠写入将触发`onReliableWriteCompleted(BluetoothGatt gatt, int status)`回调.

# [常用Ble的UUID](https://github.com/cjjwzj/SimonTeeth/blob/master/app/src/main/java/cn/sinowonder/bluetoothtest/NormalUUID.kt)

# BLE的MTU大小设置
  MTU是指在一个协议数据单元中(Protocol Data Unit, PDU)有效的最大传输Byte.
  MTU默认是23byte,但是供我们使用的只有20byte。所以有时候不能满足我们的需求，需要我们手动设置MTU的大小。
  core spec中ATT的默认MTU为23个Byte，ATT的Opcode占1个Byte、ATT的Handle占2个Byte、GATT占20个Byte.
  23Byte(ATT)=1Byte(Opcode)+2Byte(Handler)+20Byte(BATT).
  BLE版本不同MTU不同.
  
  在Android中修改MTU很简单，只需要调用`BluetoothGatt.requestMtu(int MTU)`方法即可.
  `requestMtu(intMTU)`必须在发现蓝牙服务并建立蓝牙连接之后才能调用，否则MTU会默认为20Byte.
  如果调用成功会自定回调`BluetoothGattCallback`类中的`onMtuChanged(BluetoothGatt gatt, int mtu, int status)`方法.
  修改Mtu成功必须再进行服务发现并在此服务中寻找用于通信的`characteristic`.


