叠叠花园 v3

试玩文件：
C:\Users\喻欣\Documents\Codex\2026-06-24\new-chat\outputs\garden-match-v3\garden-match-v3.html

怎么玩：
1. 点击没有被压住的卡牌。
2. 底部卡槽固定 7 个。
3. 同样卡牌凑够 3 张会自动消除。
4. 第一关是简单热身，第二关更复杂，并出现左右两列卡牌和 3 个道具。
5. 第二关道具每局各用一次：移出、撤回、洗牌。
6. 第二关全部消除后会弹出 images\love.jpg。

怎么换卡面照片：
1. 把你的图片放到 images 文件夹里，例如 images\my-photo.jpg。
2. 打开 garden-match-v3.html。
3. 找到 const cardFaces = [ ... ]。
4. 需要用照片的卡面写成：
   { id: "my-photo", label: "我的照片", image: "images/my-photo.jpg" }
5. id 不要重复，image 路径要和文件名一致。

当前已复制进来的照片：
images\love.jpg
images\sm.jpg
images\sad.jpg
images\confused.jpg
images\mushroom-head.jpg
images\shrug.jpg
