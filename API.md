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
  "drinkName": "크림 드 멘체",
  "category": "수제 리큐르",
  "alcoholic": "Alcoholic",
  "glass": "콜린스 글래스",
  "instructions": "설탕과 물을 끓여서 10 분 동안 끓인다. 시원한. 나머지 성분을 넣고 저어줍니다. 덮개를 씌우고 1 달 동안 숙성시킨다.",
  "drinkThumb": "https://www.thecocktaildb.com/images/media/drink/yxswtp1441253918.jpg",
  "ingredient01": "설탕",
  "ingredient02": "물",
  "ingredient03": "알콜 알콜",
  "ingredient04": "박하 추출물",
  "ingredient05": "식용 색소",
  "measure01": "8 cups ",
  "measure02": "6 cups ",
  "measure03": "1 pint ",
  "measure04": "1 oz pure ",
  "measure05": "1 tblsp green ",
  "EnDrinkName": "Creme de Menthe",
  "EnIngredient01": "Sugar",
  "EnIngredient02": "Water",
  "EnIngredient03": "Grain alcohol",
  "EnIngredient04": "Peppermint extract",
  "EnIngredient05": "Food coloring"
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




