## API 명세서

### BaseUrl 
* **http://15.164.22.30:8080**

### 술(재료) 검색

* GET

* api/v1/search?ingredient=vodca

* Json Document

```json
response
200
[
  "vodca", 
  "A-vodca",
  ...
]
```



### 칵테일 리스트 검색

- GET

- api/v1/search/cocktail?ingredients=보드카&ingredients=레몬&offset=0&size=14&isAlcohol=true&ingredientCount=3
  - QueryString = 
    - ingredients (array)
    - offset (num) - default(0)
    - size (num) - default(14)
    - isAlcohol (bool) - default(true)
    - ingredientCount (num) - default(0)

- Json Document

```json
response
200
[
  {
    "_id": "AWuj2MyFPXZajIsHRb7_",
    "drinkName": "크림 드 멘체",
    "alcoholic": "Alcoholic",
    "drinkThumb": "https://www.thecocktaildb.com/images/media/drink/yxswtp1441253918.jpg",
    "EnDrinkName": "Creme de Menthe"
  },
  ...
]
```

### 정적 칵테일 리스트 검색

- GET

- api/v1/search/cocktail/static

- 데이터는 10개 한정

- Json Document

```json
response
200
[
  {
    "_id": "AWuj2MyFPXZajIsHRb7_",
    "drinkName": "크림 드 멘체",
    "alcoholic": "Alcoholic",
    "drinkThumb": "https://www.thecocktaildb.com/images/media/drink/yxswtp1441253918.jpg",
    "EnDrinkName": "Creme de Menthe"
  },
  ...
]
```


### 칵테일 디테일 검색

- GET

- api/v1/search/cocktail/:id

- Json Document

```json
response
200
{
    "drinkName": "절대적으로 멋지다.",
    "enDrinkName": "Absolutely Fabulous",
    "instructions": "보드카와 크랜베리 쥬스를 쉐이커에 넣고 섞어서 유리에 넣습니다. 샴페인을 가득 채워라.",
    "enInstructions": "Mix the Vodka and Cranberry juice together in a shaker and strain into a glass. Top up with Champagne.",
    "drinkThumb": "https://www.thecocktaildb.com/images/media/drink/abcpwr1504817734.jpg",
    "glass": "샴페인 플루트",
    "enGlass": "Champagne flute",
    "category": "칵테일",
    "enCategory": "Cocktail",
    "alcoholic": "Alcoholic",
    "ingredientArray": [
        "보드카",
        "크랜베리 주스",
        "샴페인"
    ],
    "enIngredientArray": [
        "Vodka",
        "Cranberry Juice",
        "Champagne"
    ],
    "measureArray": [
        "1 샷",
        "2 샷",
        "위로 가기"
    ],
    "enMeasureArray": [
        "1 shot ",
        "2 shots ",
        "Top up with"
    ],
    "imMatches": [
        0,
        1,
        2
    ],
    "koFullIngredients": [
        "보드카 1 샷",
        "크랜베리 주스 2 샷",
        "샴페인 위로 가기"
    ],
    "enFullIngredients": [
        "Vodka 1 shot ",
        "Cranberry Juice 2 shots ",
        "Champagne Top up with"
    ]
}
```



### 칵테일 스크랩

- POST

- api/v1/user/scrap/recipe:id

- Json Document

```json
response
204 success
{}

500 error
{
  "message" : "Internal Server Error"
}
```



### 칵테일 스크랩

- GET

- api/v1/user/scrap

- Json Document

```json
response
200
[
  {
    "_id": "AWuj2MyFPXZajIsHRb7_",
    "drinkName": "크림 드 멘체",
    "alcoholic": "Alcoholic",
    "drinkThumb": "https://www.thecocktaildb.com/images/media/drink/yxswtp1441253918.jpg",
    "EnDrinkName": "Creme de Menthe"
  },
  ...
]
```




