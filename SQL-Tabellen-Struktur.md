Skripte für die Erstellung aller SQL Tabellen:


`CREATE TABLE `carts` (
  `id` int(11) NOT NULL,
  `productid` int(11) NOT NULL,
  `counter` int(11) NOT NULL,
  `updated_at` date NOT NULL,
  `created_at` date NOT NULL
) `


`CREATE TABLE `productbuttons` (
  `id` int(11) NOT NULL,
  `productid` int(11) NOT NULL,
  `senderid` varchar(11) NOT NULL,
  `updated_at` date NOT NULL,
  `created_at` date NOT NULL
) `

`
CREATE TABLE `products` (
  `id` int(11) NOT NULL,
  `name` varchar(30) NOT NULL,
  `price` float DEFAULT NULL,
  `updated_at` date NOT NULL,
  `created_at` date NOT NULL
)`

`
CREATE TABLE `senders` (
  `id` int(11) NOT NULL,
  `macaddress` varchar(16) NOT NULL,
  `created_at` date DEFAULT NULL,
  `updated_at` date NOT NULL,
  `comment` varchar(600) NOT NULL
) `