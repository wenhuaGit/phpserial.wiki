假设： 1为开启； 0为关闭

1. 导入串口操作类

2. 实例化串口操作类
$serial = new PhpSerial;

3. 配置相关参数
$serial->deviceSet('/dev/ttyUSB0');
$serial->confBaudRate(9600);
$serial->confParity('none');
$serial->confCharacterLength(8);
$serial->confStopBits(1);
$serial->confFlowControl('none');
$serial->deviceOpen();

if($status == 1){
  $serial->sendMessage("\x55\x01\x12\x00\x00\x00\x01\x69");
} else {
  $serial->sendMessage("\x55\x01\x11\x00\x00\x00\x01\x68");
}

$read = $serial->readPort();
$serial->diviceClose();



