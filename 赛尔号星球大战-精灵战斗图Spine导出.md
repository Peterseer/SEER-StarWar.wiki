# 所需工具：
* AzurLanSpineDecoder （源项目地址:https://github.com/azurlane-doujin/AzurLaneSpineCharacterDecoder） -azurlane-doujin
* AssetStudio (源项目地址：https://github.com/Perfare/AssetStudio)
下载链接→
https://github.com/azurlane-doujin/AzurLaneSpineCharacterDecoder/releases/tag/1.2
https://github.com/Perfare/AssetStudio/releases/tag/v0.15.0

根据项目操作先将AzurLanSpineDecoder解压出来。

## AssetStudio解压：
在星球大战项目安装包或后续追加文件中找到res/prefab/ 文件夹，并在其中找到anim_精灵名称拼音.unity3d的文件，用AssetStudio打开，然后选择上方菜单栏的Export选项，并导出。
导出后的文件有MonoBehaviour,Shader,TextAsset,Texure2D。
![](https://github.com/Peterseer/SEER-StarWar/blob/master/images/%24%5D15JE%5BK%60KU%5B%5DB~7QA%24GG%5BT.png)
 我们主要用到的是TextAsset中的atlas文件和skel文件还有Texture2D中的图片文件。刚导出的项目TextAsset中的atlas和skel后缀都是带有prefab，需要把这个.prefab后缀删去，仅保留atlas和skel。然后我们接下来需要decode其中的skel文件。
![](https://github.com/Peterseer/SEER-StarWar/blob/master/images/8)%60DQ36%5B%249B7JU~%5BMFHAE(O.png)

## AzurLanSpineDecoder 反编译skel文件
星球大战中的动画文件是由spine软件导出的，其中的skeleton骨骼文件被导出成了二进制或加密格式。所以如果我们想重新打开则需要反编译这个skel文件成json骨骼格式。
运行AzurLanSpineDecoder中的azurlanespine.jar， Ctrl+O打开我们刚才导出动画的skel文件，软件背景会变为白色，然后按空格即可成功导出解码后的json文件（详细教程见原作者专栏https://www.bilibili.com/read/cv2607905）
完成后我们将json文件放到导出的动画文件夹下，我们再把TextAsset文件夹下的atlas文件拿出来，还有Texture2D文件夹下的图片文件，一起放到主目录下，我们一共有三个Spine的核心文件。
![](https://github.com/Peterseer/SEER-StarWar/blob/master/images/TBG_FV3S%60QG(Z%40V%40KIUKYI7.png)