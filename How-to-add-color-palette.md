Our [interactive color palette website](https://railmapgen.github.io/rmg-palette/) is online! 🎉

By using this website, you can add a new city or edit an existing city . Our bot will also simplify the process to open a change request.

![image](https://user-images.githubusercontent.com/3353040/175966061-f3a2477f-bbf6-4e7d-b55a-f41d687ffdc5.png)

![image](https://user-images.githubusercontent.com/3353040/175966175-adbfc334-47b0-426e-bc16-6f4924229bbf.png)

![image](https://user-images.githubusercontent.com/3353040/175966847-fa831fc0-2022-4db8-b140-d121ce58671b.png)

![image](https://user-images.githubusercontent.com/3353040/175966739-bcc5c1e9-cd30-4110-969e-ea4455976908.png)

Below are manuals for the previous submitting process which is not recommended anymore.

---

This is the manual on how to add color palettes for [*RailMapGenerator*](https://github.com/railmapgen/rmg), the underlying metro line color database for cities around the world.

To begin with, make sure you have the accurate data below.

1. Data source where you get these colors.
2. City name in English.
3. Line names in English, and their own language (if applicable and not shown in the *Appendix A: Known Languages*).
4. Corresponding rgb line colors in HEX format.
5. Corresponding rgb foreground colors in HEX format (the text color).
6. The [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1) the city is located in.
7. The [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its language name in English if the city name is officially spelled in a language other than English.

---

## Step by step procedure

Baku, a city in Azerbaijan.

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

## Example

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

## Appendix A: Known Languages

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
