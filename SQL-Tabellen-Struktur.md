Skripte für die Erstellung aller SQL Tabellen:

```
CREATE TABLE `carts` (
  `id` int(11) NOT NULL,
  `productid` int(11) NOT NULL,
  `counter` int(11) NOT NULL,
  `updated_at` date NOT NULL,
  `created_at` date NOT NULL
)
```

=> Die Tabelle carts umfasst alle Produkte die gerade auf dem Einkaufszettel stehen.

```
CREATE TABLE `productbuttons` (
  `id` int(11) NOT NULL,
  `productid` int(11) NOT NULL,
  `senderid` varchar(11) NOT NULL,
  `updated_at` date NOT NULL,
  `created_at` date NOT NULL
)
```

=> Die Tabelle Productbuttons ist eine Zuordnung von den Senderids zu den Productids
```
CREATE TABLE `products` (
  `id` int(11) NOT NULL,
  `name` varchar(30) NOT NULL,
  `price` float DEFAULT NULL,
  `updated_at` date NOT NULL,
  `created_at` date NOT NULL
)
```

=> Die Tabelle Produkte umfasst alle Produkte, die der Nutzer eingetragen hat

```
CREATE TABLE `senders` (
  `id` int(11) NOT NULL,
  `macaddress` varchar(16) NOT NULL,
  `created_at` date DEFAULT NULL,
  `updated_at` date NOT NULL,
  `comment` varchar(600) NOT NULL
)
```

=> Die Tabelle senders umfasst alle Buttons, die registriert sind