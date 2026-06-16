> [!IMPORTANT]
> 中文教程：[《PIDS 广告追加教程》](https://forum.ziyuesinicization.site/d/176)

**Passenger Information Display System (Tianjin)** supports customizing the advertisements which display on the right. For creating your own advertisements, you need to add the config file to your resource pack.

## Glossary

* **Category**: a collection of advertisements. When configuring PIDS, this is the smallest unit that can configure.
* **Advertisement**: an image with a scrolling text. When the text scrolls gone, PIDS will display the next advertisement in the category.

## Tutorial

1. Creating a resource pack.
2. Creating a folder called **"tjmetro"** in the assets folder.
3. Creating a JSON called **"pids_tianjin_ads.json"** in tjmetro folder. The structure of this JSON is as follows.

## Structure

```json
{
    "tjmetro": {
        "name": "advertisement.tjmetro.name",
        "description": "advertisement.tjmetro.description",
        "color": "CB1C1C",
        "advertisements": [
            {
                "image": "tjmetro:advertisements/banner.png",
                "text": "advertisement.tjmetro.banner",
                "url": null
            },
            {
                "image": "tjmetro:advertisements/weblate.png",
                "text": "advertisement.tjmetro.weblate",
                "url": "https://weblate.ziyuesinicization.site/engage/tianjin-metro/"
            },
            {
                "image": "tjmetro:advertisements/bde.png",
                "text": "advertisement.tjmetro.bde",
                "url": "https://modrinth.com/mod/bde"
            }
        ]
    }
}
```

### Category

* "tjmetro" is the unique ID of the category.
* "name" is the name that will be displayed on the category selector. You can set it as a literal text or a translation key.
* "description" is the description that will be displayed on the category selector. You can set it as a literal text or a translation key.
* "color" is a hex RGB color code that represents the color of the category.
* "advertisements" is an array that contains all the advertisements that belong to this category.

### Advertisement

* "image" is the image that shows on PIDS. Requires a [resource location](https://minecraft.wiki/w/Resource_location). **The aspect ratio of images should be 1.82.** The recommended resolution is 512*281.
* "text" is the text that scrolling on PIDS. You can set it as a literal text or a translation key.
* "url" is a link that can be opened when the player clicks the PIDS. If the advertisement has no link, remove this key or set as `null`, or leave an empty string.