Welcome to the ROSIntegration wiki!

# ROSIntegration Plugin for Unreal Engine 4

　このプラグインは、あなたのUnreal Engine ProjectにROSサポートを追加します。  
異なる共通プラットフォームで使用するように設計されています。  
現在、WindowsとLinuxは直接サポートされています。

ROSの世界への接続は、http://wiki.ros.org/rosbridge_suite と https://github.com/sanic/rosbridge2cppで行います。

# Description

このプラグインには、ユーザーが実行中のroscoreと通信するための基本的なデータ構造が含まれています。現在、ROSトピックとROSサービスがサポートされています。

大きなメッセージ（たとえばImage Streams）のパフォーマンスを向上させるため、このプラグインは、バイナリデータをコンパクトに転送するためにhttp://bsonspec.org/を利用しています。

このプラグインの背後にあるコアコミュニケーションライブラリは、https://github.com/sanic/rosbridge2cppです。これにより、Unreal Engineで必ずしも使用していない人がコアコミュニケーション機能を開発、テスト、改善することができます。

ROS WrapperクラスまたはUnreal ActorComponents固有のフォームでAdvertise / Subscribe / Publishなどの機能を使用することにより、ROS機能をUObjectまたはAActorsに追加できます。これには現在、AAComに追加して座標をTFに簡単に公開できるActorComponentが含まれています。 Unreal ProjectでVision Supportが必要な場合は、このプラグインと互換性のあるROSIntegrationVisionプラグイン（https://github.com/code-iai/ROSIntegrationVision/）を追加することもできます。

# Dependencies of this Plugin

このプラグインはBSONを利用してバイナリデータの転送速度を向上させます。 http://mongoc.org/libbson/を使用して、ROS通信プロトコル全体をエンコードしてデコードします。 BSONはUnreal Engineに含まれていないので（まだ）、このコードにこのコードを追加する必要があります。 現在、このプラグインには、Windows x64およびLinux x64用の事前コンパイル済みのlibbsonが付属しており、追加の設定は必要ありません。

UnrealとROSの間の通信を可能にするには、bson_modeを使用して実行中のROSBridge（https://github.com/RobotWebTools/rosbridge_suite）が必要です。 ROSキネティックスの例として、次のものをインストールできます。

sudo apt-get install ros-kinetic-rosbridge-suite
注意：完全なBSONサポートを得るには、version => 0.8.0のrosbridgeを使用してください。 rosbridgeをインストールした後、bson_modeを次のように有効にすることができます：

roslaunch rosbridge_server rosbridge_tcp.launch bson_only_mode：= True
このプラグインは、Unreal Engineのバージョンでテストされています。

4.17.3
4.18.2
4.18.3
4.19.1,4.19.2

# Usage

## Setting up the plugin


956/5000
新しいC ++ Unrealプロジェクトを作成するか、既存のプロジェクトを開きます。 BPのみのプロジェクトではプラグインが自動的にコンパイルされないことがあります（この問題を参照）。

このリポジトリをUnrealプロジェクトのプラグイン/フォルダに追加します（フォルダをMyUnrealProject / Plugins / ROSIntegration / ROSIntegration.upluginのようにコピーします）。

あなたのプロジェクトを開いて、あなたのUE4プロジェクトのプラグインを有効にし、編集 - >プラグインに行きます。 "other"セクションでROSIntegrationを検索し、それを有効にします。

エディタを再起動し、新しいプラグインのコードがビルドされていることを確認します。

ROSBridgeサーバーを指定するには、ROSIntegrationGameInstanceから継承するカスタムGameInstanceを作成する必要があります

コンテンツブラウザでROSIntegrationGameInstanceを検索します（コンテンツブラウザの右下にある[表示オプション]> [プラグインコンテンツを表示]を有効にする必要があります）。

右クリックし、ROSIntegrationGameInstanceに基づいて新しいC ++またはBlueprintクラスを作成します

![](https://github.com/code-iai/ROSIntegration/raw/master/Documentation/ue4-setup-01.png)

新しいC ++クラス/ Blueprintオブジェクトを開き、ROSBridgeSeverHostとROSBridgeServerPortの値を変更します

![](https://github.com/code-iai/ROSIntegration/raw/master/Documentation/ue4-setup-02.png)

プロジェクト設定>マップとモードを開き、ROSIntegrationGameInstanceではなく新しいGameInstanceオブジェクトに一致するようにGameInstanceを設定します!

[](https://github.com/code-iai/ROSIntegration/raw/master/Documentation/ue4-setup-03.png)

すべてを保存することを忘れないでください（Ctrl + Shift + S）

場合によっては（例えばLinuxの場合）、プラグインの新しいヘッダファイルを取得するために、UE4のGenerate Project Filesアクションを呼び出す必要があるかもしれません。

# C++ Topic Publish Example

始めに、新しいC ++アクターを作成し、BeginPlayイベントでメッセージを1回公開することができます。 あなたの世界に置かれている任意のアクタのBeginPlay（）メソッドに次のコードを追加して、ROSへの接続が機能しているかどうかを確認します。

```
#include "ROSIntegration/Classes/RI/Topic.h"
#include "ROSIntegration/Classes/ROSIntegrationGameInstance.h"
#include "ROSIntegration/Public/std_msgs/String.h"

// Initialize a topic
UTopic *ExampleTopic = NewObject<UTopic>(UTopic::StaticClass());
UROSIntegrationGameInstance* rosinst = Cast<UROSIntegrationGameInstance>(GetGameInstance());
ExampleTopic->Init(rosinst->ROSIntegrationCore, TEXT("/example_topic"), TEXT("std_msgs/String"));

// (Optional) Advertise the topic
ExampleTopic->Advertise();

// Publish a string to the topic
TSharedPtr<ROSMessages::std_msgs::String> StringMessage(new ROSMessages::std_msgs::String("This is an example"));
ExampleTopic->Publish(StringMessage);
```

# C++ Topic Subscribe Example

```
#include "ROSIntegration/Classes/RI/Topic.h"
#include "ROSIntegration/Classes/ROSIntegrationGameInstance.h"
#include "ROSIntegration/Public/std_msgs/String.h"

// Initialize a topic
UTopic *ExampleTopic = NewObject<UTopic>(UTopic::StaticClass());
UROSIntegrationGameInstance* rosinst = Cast<UROSIntegrationGameInstance>(GetGameInstance());
ExampleTopic->Init(rosinst->ROSIntegrationCore, TEXT("/example_topic"), TEXT("std_msgs/String"));

// Create a std::function callback object
std::function<void(TSharedPtr<FROSBaseMsg>)> SubscribeCallback = [](TSharedPtr<FROSBaseMsg> msg) -> void
{
    auto Concrete = StaticCastSharedPtr<ROSMessages::std_msgs::String>(msg);
    if (Concrete.IsValid())
    {
        UE_LOG(LogTemp, Log, TEXT("Incoming string was: %s"), (*(Concrete->_Data)));
    }
    return;
};

// Subscribe to the topic
ExampleTopic->Subscribe(SubscribeCallback);
```

# Blueprint Topic Subscribe Example

Topicクラスに基づいて青写真を作成します。
トピックを購読する。
メッセージが到着したときに何が起こるかを定義する。

![](https://github.com/code-iai/ROSIntegration/raw/master/Documentation/bp_topic-01.png)

Open Level Bluprintなどのトピックを使用したい他のユーザー
意味のある外側を持つクラスからコンストラクトオブジェクトを介して青写真をインスタンス化し、その生涯と所属を定義します。

![](https://github.com/code-iai/ROSIntegration/raw/master/Documentation/bp_topic-02.png)

# C++ Service Request example

TODO

# Supported Message Types

```
Topic Message Type	ROS to UE4	UE4 to ROS
std_msgs/Header	✓	✓
std_msgs/String	✓	✓
std_msgs/Float32	✓	✓
std_msgs/Float32MultiArray	✓	✓
std_msgs/MultiArrayDimension	✓	✓
std_msgs/MultiArrayLayout	✓	✓
tf2_msgs/TFMessage	✘	✓
geometry_msgs/Point	✓	✓
geometry_msgs/Pose	✓	✓
geometry_msgs/PoseStamped	✓	✓
geometry_msgs/PoseWithCovariance	✓	✓
geometry_msgs/Quaternion	✓	✓
geometry_msgs/Transform	✓	✓
geometry_msgs/TransformStamped	✓	✓
geometry_msgs/Twist	✓	✓
geometry_msgs/TwistWithCovariance	✓	✓
geometry_msgs/Vector3	✓	✓
grid_map_msgs/GridMap	✓	✓
grid_map_msgs/GridMapInfo	✓	✓
nav_msgs/Odometry	✓	✓
sensor_msgs/CameraInfo	✘	✓
sensor_msgs/Image	✘	✓
sensor_msgs/PointCloud2	✘	✓
sensor_msgs/RegionOfInterest	✘	✘
Service Message Type	ROS to UE4	UE4 to ROS
rospy_tutorials/AddTwoIntsRequest	✓	✓
rospy_tutorials/AddTwoIntsResponse	✓	✓
```

# FAQ

質問：My Topic / Serviceがクローズ/未処理になったり、Begin Playから1分後にUE4がクラッシュします。 回答：UE4のガベージコレクションに関する問題が発生する可能性があります。 クラスメンバーの属性をUPROPERTYとして宣言してください。 下記もご覧ください：https://github.com/code-iai/ROSIntegration/issues/32