以目前的 `develop` branch 上的 DM5 漫畫爬蟲，[`dm5.js`](https://github.com/Yukaii/ComicsScroller/blob/develop/src/comics/dm5.js) 為例，列出需實作的內容。

### 實作

各 instance variable 在 `constructor` 建構子中初始化，在 `getChapters` public method 中設置。

例如：

```js
constructor(chapterID, options={}) {
  super();
  ...
  this.comicID = null;
  this.comicName = null;
  ...
}
```

#### Instance Variables

- `comicID`
- `comicName`

`comicID` 為每本漫畫唯一的編碼，例如：DM5 站臺使用中文拼音作為 id，`manhua-yiquanchaoren` 代表「一拳超人」

`comicName`，漫畫的名字，比如「一拳超人」、「獵人」等

#### Public Methods

返回值皆為 `Promise`，處裡非同步。

- `getChapters() => Promise`
- `getChapterImages(cid) => Promise`

`cid` 即為 chapter id 之縮寫，各家漫畫皆需要按照此規格定義，為一字串。


`getChapters()` 方法返回一物件陣列，如：

```js
[
  {
    title: "17 話",
    link: "http://......",
    cid: "12345"
  },
  ...
]
```

`getChapterImages(cid)` 方法透過 `getChapters` 方法回傳之 chapter 物件的 cid 抓取每章漫畫圖片，回傳值為一陣列如下：

```js
[
  "https://i.imgur.com/asdf.png",
  "https://i.imgur.com/zxcvf.png",
  ...
]
```

### 使用方法

丟入 comicID 或是 chapterID 產生實例，例如

```js
var comic = new DM5("12345");

var chapters = await comic.getChapters();
console.log(chapters[0]) // => { title: "12 話", link: "http://....", cid: "11234" }

var images = await comic.getChapterImages(chapters[0].cid);
console.log(images[0]) // => "https://i.imgur.com/5mJ47.png"
```

預計新增更多漫畫站點，比如某 E、Ex 站啦或啥的。