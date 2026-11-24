## 1. Product

Полная модель товара, получаемого из DummyJSON API.

```ts
interface Product {
  id: number;
  title: string;
  description: string;
  category: string;
  price: number;
  discountPercentage: number;
  rating: number;
  stock: number;
  tags: string[];
  brand?: string | null;
  sku: string;
  weight: number;
  dimensions: Dimension;
  warrantyInformation: string;
  shippingInformation: string;
  availabilityStatus: string;
  reviews: Review[];
  returnPolicy: string;
  minimumOrderQuantity: number;
  meta: Meta;
  thumbnail: string;
  images: string[];
}
```

Дополнительные вложенные модели:

```ts
interface Dimension {
  width: number;
  height: number;
  depth: number;
}

interface Review {
  rating: number;
  comment: string;
  date: string;
  reviewerName: string;
  reviewerEmail: string;
}

interface Meta {
  createdAt: string;
  updatedAt: string;
  barcode: string;
  qrCode: string;
}
```

Полная модель используется, в частности, при получении подробной информации о товаре.

## 2. ProductCard

Для отображения списка товаров используется отдельная облегчённая модель `ProductCard`.

```ts
interface ProductCard {
  id: number;
  title: string;
  category: string;
  price: number;
  discountPercentage: number;
  rating: number;
  stock: number;
  tags: string[];
  brand?: string | null;
  images: string[];
}
```

**Причина разделения:** для каталога не требуется загружать все подробности каждого товара. API-запрос использует параметр `select`, чтобы получать только необходимые поля.

## 3. ProductCards

Ответ API со списком товаров.

```ts
interface ProductCards {
  products: ProductCard[];
  total: number;
  skip: number;
  limit: number;
}
```

Поля:

- `products` — список товаров;
- `total` — общее количество найденных товаров;
- `skip` — количество пропущенных записей;
- `limit` — максимальное количество записей в ответе.

Эта структура используется для реализации пагинации каталога.

## 4. CartItem

Модель элемента корзины.

```ts
interface CartItem {
  id: number;
  title: string;
  image: string;
  price: number;
  discountPercentage: number;
  quantity: number;
}
```

Корзина хранит необходимые для отображения и расчётов данные товара, а не ссылку на полный объект `Product`.

При добавлении товара данные копируются из модели `Product`:

- `id` — идентификатор товара;
- `title` — название;
- `image` — изображение (сначала `thumbnail`, затем первое изображение из `images`);
- `price` — исходная цена;
- `discountPercentage` — размер скидки;
- `quantity` — выбранное количество.

Такая структура позволяет работать с корзиной независимо от повторной загрузки полного объекта товара из API.

## 5. Хранение корзины

Отдельный интерфейс `Cart` в текущей реализации не используется.

Состояние корзины хранится в массиве `CartItem[]` внутри `src/cart/cartStore.ts`.

Для сохранения данных используется LocalStorage:

```ts
const STORAGE_KEY = "shop-cart";
```

Основные операции:

- `addToCart(product, quantity)` — добавление товара;
- `changeCartQuantity(productId, delta)` — изменение количества;
- `getCartItems()` — получение копии списка товаров;
- `getCartCount()` — получение общего количества единиц товара;
- `removeCartItem(productId)` — удаление товара.

При добавлении товара, который уже присутствует в корзине, увеличивается его количество, а новая позиция не создаётся.

## 6. Категории товаров

Для получения категорий используется endpoint DummyJSON:

```http
GET /products/categories
```

Модель категории:

```ts
interface ProductCategory {
  slug: string;
  name: string;
  url: string;
}
```

Ответ API проверяется функцией `isProductCategory`.

Категории используются для формирования фильтров и загрузки товаров определённой категории.

## 7. Расчёт стоимости

Расчёты вынесены в `src/cart/calculatePrice.ts`.

**Полная стоимость позиции:**

```ts
export function calculateUnitTotalOriginal(
  cartItem: CartItem,
): number {
  return cartItem.price * cartItem.quantity;
}
```

**Стоимость позиции с учётом скидки:**

```ts
export function calculateUnitTotal(
  cartItem: CartItem,
): number {
  return calculateDiscountPrice(
    calculateUnitTotalOriginal(cartItem),
    cartItem.discountPercentage,
  );
}
```

**Общая стоимость корзины без скидок:**

```ts
const totalOriginal = items.reduce(
  (sum, item) => sum + calculateUnitTotalOriginal(item),
  0,
);
```

**Итоговая стоимость корзины с учётом скидок:**

```ts
const totalDiscounted = items.reduce(
  (sum, item) => sum + calculateUnitTotal(item),
  0,
);
```

**Экономия:**

```ts
const savings = totalOriginal - totalDiscounted;
```

Общее количество единиц товара рассчитывается в `cartStore.ts`:

```ts
export function getCartCount(): number {
  return cartItems.reduce(
    (total, item) => total + item.quantity,
    0,
  );
}
```

Отдельная модель `CartSummary` в текущей реализации не используется. Итоговые значения вычисляются при обновлении содержимого корзины.

## 8. Валидация данных

В проекте используются runtime-валидаторы, позволяющие проверять данные, полученные от API и восстановленные из LocalStorage.

### Валидация товаров

Модуль `src/api/validators/productValidator.ts` содержит:

- `isProduct` — проверка полной модели товара;
- `isProductCard` — проверка модели карточки товара;
- `isProductCards` — проверка ответа со списком товаров.

Проверяются типы полей и структура вложенных объектов и массивов.

### Валидация категорий

Модуль `src/api/validators/categoryValidator.ts` содержит функцию `isProductCategory`, проверяющую наличие строковых полей `slug`, `name` и `url`.

### Валидация корзины

Модуль `src/validators/cartValidator.ts` содержит функцию `isCartItem`.

Проверяются следующие ограничения:

- `id` должен быть положительным безопасным целым числом;
- `title` должен быть непустой строкой;
- `image` должен быть строкой;
- `price` должен быть конечным неотрицательным числом;
- `discountPercentage` должен находиться в диапазоне от 0 до 100;
- `quantity` должен быть положительным безопасным целым числом.

При восстановлении корзины из LocalStorage:

1. Данные считываются из хранилища.
2. Выполняется JSON-десериализация.
3. Проверяется, что результат является массивом.
4. Каждый элемент проверяется через `isCartItem`.
5. Некорректные элементы отбрасываются.

Если данные отсутствуют, повреждены или имеют неподходящую структуру, приложение использует пустую корзину вместо аварийного завершения работы.

## 9. API и источники данных

Основной API:

```text
https://dummyjson.com/
```

Используемые endpoints:

| Endpoint | Назначение |
|---|---|
| `GET /products` | Получение списка товаров |
| `GET /products/:id` | Получение подробной информации о товаре |
| `GET /products/categories` | Получение категорий |
| `GET /products/category/:slug` | Получение товаров категории |
| `GET /products/search?q=:query` | Поиск товаров |

Для запросов списка товаров и поиска поддерживаются параметры пагинации и сортировки.

Корзина и пользовательские настройки хранятся локально в браузере и не отправляются на DummyJSON для постоянного сохранения.