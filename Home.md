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