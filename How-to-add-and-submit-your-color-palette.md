Hi, welcome to RMG Palette.

Since most palettes from RMG are submitted by contributors who support us, to speed our process to accept any new color contribution, we introduced our [interactive color palette website](https://railmapgen.github.io/rmg-palette/) so you can now add or update palette of new or existing cities. Our bot will also simplify the process to open a change request.

The below part will help you understand how to use interactive color palette and submit your palette correctly.

## Add or edit color directly on the palette website (Recommended)
To begin with, make sure you have the accurate data below.

1. Data source where you get these colors.
2. City name in English, Simplified Chinese and Traditional Chinese.
3. Line names in English, Simplified Chinese, Traditional Chinese, and their own language.
4. Corresponding rgb line colors in HEX format.
5. Corresponding rgb foreground colors (black or white).

---

In the following steps, we use Shanghai, a city in China, as an example.

1. After you opened the palette website, click the  "Country/Region" menu to choose the country/region.
2. After the list of all cities belonging to the country/region you choose to appear, find the city you want to edit and click the button with a pencil icon to edit. If the city you want to edit is not available in the list, click "Add a city" at the top right of your browser page.

![image](https://user-images.githubusercontent.com/3353040/175966061-f3a2477f-bbf6-4e7d-b55a-f41d687ffdc5.png)

![image](https://user-images.githubusercontent.com/3353040/175966175-adbfc334-47b0-426e-bc16-6f4924229bbf.png)

3. When you opened the edit page, you can feel free to add a new color or edit the existing color. Please notice, if you choose to add new color to the palette, do not delete other existing entries.

![image](https://user-images.githubusercontent.com/3353040/175966847-fa831fc0-2022-4db8-b140-d121ce58671b.png)

4. If you finished editing, click "Submit", then click "1-click open issue". If you are facing some trouble by clicking "1-click open issue", click "copy" and follow the instruction on the window shown below:

![image](https://user-images.githubusercontent.com/3353040/175966739-bcc5c1e9-cd30-4110-969e-ea4455976908.png)

5. Once you opened the issue editor, replace:

> Please provide any source or justification or we will not proceed with your request. (REPLACE ME)

with the metro system's official and Wikipedia page with the source, you used to edit/add color. This part is important because we won't accept any submission without a good color source.

![image](https://user-images.githubusercontent.com/98044618/180812912-5d2ce619-99c0-4f84-9371-7966355da66e.png)

6. Click "Submit new issue", that's it, you successfully submit your color palette.

## Legacy contribution process (Not recommended)

The following part is the old way to submit your palette. Since it needs spend more time to complete, and it may let you mistakenly submit an empty palette (like the screenshot below), this way is not recommended.

![image](https://user-images.githubusercontent.com/98044618/180816436-8c27429b-934e-4253-9818-9572aeb040fc.png)

To begin with, make sure you have the accurate data below.

1. Data source where you get these colors.
2. City name in English, Simplified Chinese and Traditional Chinese.
3. Line names in English, Simplified Chinese, Traditional Chinese., and their own language (if applicable and not shown in the *Appendix A: Known Languages*).
4. Corresponding rgb line colors in HEX format.
5. Corresponding rgb foreground colors in HEX format (the text color).
6. The [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1) the city is located in.
7. The [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its language name in English if the city name is officially spelled in a language other than English.

---
In the following steps, we use Baku, a city in Azerbaijan, as an example.

1. Data source:

    ```
    Wikipedia https://en.wikipedia.org/wiki/Baku_Metro
    Official website http://www.metro.gov.az/en/
    ```

    > As precise as it could be. 😄

    > Feel free to leave the Wikipedia link blank if you find any difficulties in visiting this website.

2. ISO language name and its `639-1` language code, if applicable and not shown in the *Appendix A: Known Languages*:

    ```
    Azerbaijani = 'az'
    ```

    > `Azerbaijani` is its language name and `az` is its 639-1 language code.

    > See [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

3. Country code and city names in several languages:

    ```json
    {
        "id": "baku",
        "country": "AZ",
        "name": {
            "en": "Baku",
            "az": "Bakı",
            "zh-Hans": "巴库",
            "zh-Hant": "巴庫"
        }
    }
    ```

    > The id should be the city name in lower case with quotation marks around.

    > For the `country` field, see [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1).

    > The `az` in `name` field is exactly what you texted in `2. ISO language name and its 639-1 language code, if applicable:`.

    > Country variants can be combined or further extended like
    ```json
    {
        "name": {
            "zh": "北京"
        }
    }

    {
        "name": {
            "zh-Hans": "旧金山",
            "zh-HK": "三藩市",
            "zh-TW": "舊金山"
        }
    }
    ```

4. Color and foreground color for each line:

    ```json
    {
        "id": "red",
        "name": {
            "en": "Red Line",
            "az": "Qırmızı xətt",
            "zh-Hans": "红线",
            "zh-Hant": "紅線",
        },
        "colour": "#EE1D23",
        "fg": "#000"
    }
    ```

    > Add `fg: #000,` if the foreground color needs to be black, and remove this line if it should be white.

    > The `az` in `name` is exactly what you entered in `2. ISO language name and its `639-1` language code, if applicable:`.

### Example

Sankt Peterburg, a city in Russia.

```
1. Data source:
[Wikipedia](http://en.wikipedia.org/wiki/Saint_Petersburg_Metro)
[Official website](http://www.metro.spb.ru/)

2. ISO language name and its `639-1` language code, if applicable:
Russian = 'ru',

3. Country code and city names in several languages:
{
    "id": "sanktPeterburg",
    "country": "RU",
    "name": {
        "en": "Sankt-Peterburg",
        "ru": "Санкт-Петербург",
        "zh-Hans": "圣彼得堡",
        "zh-Hant": "聖彼得堡",
    },
},

4. Color and foreground color for each line:
[
    {
        "id": "spg1",
        "name": {
            "en": "Line 1",
            "ru": "Линия 1",
            "zh-Hans": "1号线",
            "zh-Hant": "1號線"
        },
        "colour": "#D51D2E"
    },
    {
        "id": "spg2",
        "name": {
            "en": "Line 2",
            "ru": "Линия 2",
            "zh-Hans": "2号线",
            "zh-Hant": "2號線"
        },
        "colour": "#177ECE"
    }
]

```

### Appendix A: Known Languages

```
    Azerbaijani = 'az',
    Arabic = 'ar',
    Catalan = 'ca',
    Chinese = 'zh',
    ChineseCN = 'zh-CN',
    ChineseSimp = 'zh-Hans',
    ChineseTrad = 'zh-Hant',
    ChineseHK = 'zh-HK',
    ChineseTW = 'zh-TW',
    English = 'en',
    French = 'fr',
    Gaelic = 'ga',
    German = 'de',
    Hindi = 'hi',
    Japanese = 'ja',
    Korean = 'ko',
    Malay = 'ms',
    Norwegian = 'no',
    Spanish = 'es',
    Persian = 'fa',
    Portuguese = 'pt',
    Romanian = 'ro',
    Russian = 'ru',
    Swedish = 'sv',
    Turkish = 'tr',
```
