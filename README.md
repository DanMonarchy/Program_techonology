# Практические задания по C# (LINQ) — Варианты 6–10

## Общий метод вывода

```csharp
static void Print(string title, IEnumerable items)
{
    Console.WriteLine(title);
    foreach (var item in items)
        Console.WriteLine(item);
    Console.WriteLine();
}
```

---

## Вариант 6

### Вызовы

```csharp
Print("Задача 1", GetPopularProducts(orders));
Print("Задача 2", GetCustomerLevels(customers));
```

### Функции

```csharp
static IEnumerable GetPopularProducts(List<Order> orders)
{
    return orders
        .SelectMany(o => o.Items.Select(i => new { OrderId = o.Id, Name = i.Product.Name, i.Quantity }))
        .GroupBy(x => x.Name)
        .Select(g => new ProductPopularity
        {
            Product = g.Key,
            UnitsSold = g.Sum(x => x.Quantity),
            OrdersCount = g.Select(x => x.OrderId).Distinct().Count()
        })
        .Where(p => p.UnitsSold >= 4)
        .OrderByDescending(p => p.UnitsSold)
        .ThenBy(p => p.Product);
}

static IEnumerable GetCustomerLevels(List<Customer> customers)
{
    return from c in customers
           where c.Age >= 18
           let total = c.Orders.Sum(o => o.Total)
           let level = total > 100000 ? "VIP" : "обычный"
           orderby total descending
           select new CustomerLevel
           {
               Name = c.Name,
               Total = total,
               Level = level
           };
}
```

### Классы

```csharp
public class ProductPopularity
{
    public string Product { get; set; } = "";
    public int UnitsSold { get; set; }
    public int OrdersCount { get; set; }

    public override string ToString() => $"{Product}: продано {UnitsSold}, заказов {OrdersCount}";
}

public class CustomerLevel
{
    public string Name { get; set; } = "";
    public decimal Total { get; set; }
    public string Level { get; set; } = "";

    public override string ToString() => $"{Name}: сумма {Total:F0}, уровень {Level}";
}
```

---

## Вариант 7

### Вызовы

```csharp
Print("Задача 1", GetCityRoster(customers));
Print("Задача 2", GetAccessoryOrders(orders, customers));
```

### Функции

```csharp
static IEnumerable GetCityRoster(List<Customer> customers)
{
    return customers
        .GroupBy(c => c.City)
        .Where(g => g.Any(c => c.Age >= 18))
        .OrderBy(g => g.Key)
        .Select(g => new CityRoster
        {
            City = g.Key,
            Names = string.Join(", ", g.Select(c => c.Name).OrderBy(n => n))
        });
}

static IEnumerable GetAccessoryOrders(List<Order> orders, List<Customer> customers)
{
    return from o in orders
           join c in customers on o.CustomerId equals c.Id
           let accItems = o.Items.Where(i => i.Product.Category.Name == "Аксессуары")
           let accSum = accItems.Sum(i => i.Quantity * i.UnitPrice)
           where accSum >= 5000
           orderby accSum descending
           select new AccessoryOrder
           {
               OrderId = o.Id,
               Customer = c.Name,
               AccessoriesSum = accSum
           };
}
```

### Классы

```csharp
public class CityRoster
{
    public string City { get; set; } = "";
    public string Names { get; set; } = "";

    public override string ToString() => $"{City}: {Names}";
}

public class AccessoryOrder
{
    public int OrderId { get; set; }
    public string Customer { get; set; } = "";
    public decimal AccessoriesSum { get; set; }

    public override string ToString() => $"Заказ {OrderId}, {Customer}: аксессуаров на {AccessoriesSum:F0}";
}
```

---

## Вариант 8

### Вызовы

```csharp
Print("Задача 1", GetAgeGroups(customers));
Print("Задача 2", GetPricyPositionOrders(customers));
```

### Функции

```csharp
static IEnumerable GetAgeGroups(List<Customer> customers)
{
    return customers
        .GroupBy(c => c.Age < 18 ? "до 18" : c.Age <= 35 ? "18-35" : "старше 35")
        .Select(g => new AgeGroupStat
        {
            Group = g.Key,
            CustomersCount = g.Count(),
            AverageAge = g.Average(c => c.Age)
        })
        .OrderByDescending(s => s.CustomersCount);
}

static IEnumerable GetPricyPositionOrders(List<Customer> customers)
{
    return from c in customers
           from o in c.Orders
           let avgPosition = o.Total / o.Items.Count
           where avgPosition > 40000
           orderby avgPosition descending
           select new OrderAverage
           {
               Customer = c.Name,
               OrderId = o.Id,
               AveragePositionPrice = avgPosition
           };
}
```

### Классы

```csharp
public class AgeGroupStat
{
    public string Group { get; set; } = "";
    public int CustomersCount { get; set; }
    public double AverageAge { get; set; }

    public override string ToString() => $"{Group}: клиентов {CustomersCount}, средний возраст {AverageAge:F2}";
}

public class OrderAverage
{
    public string Customer { get; set; } = "";
    public int OrderId { get; set; }
    public decimal AveragePositionPrice { get; set; }

    public override string ToString() => $"{Customer}, заказ {OrderId}: средняя позиция {AveragePositionPrice:F2}";
}
```

---

## Вариант 9

### Вызовы

```csharp
Print("Задача 1", GetRepeatCustomers(orders));
Print("Задача 2", GetDiscountedProducts(products));
```

### Функции

```csharp
static IEnumerable GetRepeatCustomers(List<Order> orders)
{
    return orders
        .GroupBy(o => o.Customer.Name)
        .Where(g => g.Count() > 1)
        .Select(g => new
        {
            Name = g.Key,
            Count = g.Count(),
            First = g.Min(o => o.CreatedAt),
            Last = g.Max(o => o.CreatedAt)
        })
        .OrderBy(x => x.First)
        .Select(x => new RepeatCustomer
        {
            Customer = x.Name,
            OrdersCount = x.Count,
            FirstOrder = x.First,
            LastOrder = x.Last,
            DaysBetween = (x.Last - x.First).Days
        });
}

static IEnumerable GetDiscountedProducts(List<Product> products)
{
    return from p in products
           where p.Price > 5000
           let discounted = p.Price * 0.85m
           let discount = p.Price - discounted
           orderby discount descending
           select new DiscountInfo
           {
               Product = p.Name,
               Category = p.Category.Name,
               Discounted = discounted,
               Discount = discount
           };
}
```

### Классы

```csharp
public class RepeatCustomer
{
    public string Customer { get; set; } = "";
    public int OrdersCount { get; set; }
    public DateTime FirstOrder { get; set; }
    public DateTime LastOrder { get; set; }
    public int DaysBetween { get; set; }

    public override string ToString() => $"{Customer}: заказов {OrdersCount}, с {FirstOrder:dd.MM.yyyy} по {LastOrder:dd.MM.yyyy} ({DaysBetween} дн.)";
}

public class DiscountInfo
{
    public string Product { get; set; } = "";
    public string Category { get; set; } = "";
    public decimal Discounted { get; set; }
    public decimal Discount { get; set; }

    public override string ToString() => $"{Product} ({Category}): со скидкой {Discounted:F0}, скидка {Discount:F0}";
}
```

---

## Вариант 10

### Вызовы

```csharp
Print("Задача 1", GetProductsPage(products));
Print("Задача 2", GetRareCustomers(customers, orders));
```

### Функции

```csharp
static IEnumerable GetProductsPage(List<Product> products)
{
    const int pageSize = 3;
    const int page = 2;
    return products
        .OrderByDescending(p => p.Price)
        .ThenBy(p => p.Name)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new ProductPrice
        {
            Product = p.Name,
            Category = p.Category.Name,
            Price = p.Price
        });
}

static IEnumerable GetRareCustomers(List<Customer> customers, List<Order> orders)
{
    return from c in customers
           join o in orders on c.Id equals o.CustomerId into customerOrders
           let ordersCount = customerOrders.Count()
           let total = customerOrders.Sum(o => o.Total)
           where ordersCount <= 1
           orderby ordersCount, c.Name
           select new CustomerOrders
           {
               Customer = c.Name,
               OrdersCount = ordersCount,
               Total = total
           };
}
```

### Классы

```csharp
public class ProductPrice
{
    public string Product { get; set; } = "";
    public string Category { get; set; } = "";
    public decimal Price { get; set; }

    public override string ToString() => $"{Product} ({Category}): {Price:F0}";
}

public class CustomerOrders
{
    public string Customer { get; set; } = "";
    public int OrdersCount { get; set; }
    public decimal Total { get; set; }

    public override string ToString() => $"{Customer}: заказов {OrdersCount}, сумма {Total:F0}";
}
```
