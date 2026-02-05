# Code
Consultas  Bike Stores Inc

Linguagem SQL Server

// Listando os cliente que não possuem compras
select * 
from customers c
left join orders o on c.customer_id = o.customer_id
where  o.order is null

// Listando os produtos que não foram comprados
select * 
from products p
left join order_items oi on p.product_id = oi.product_id
where oi.product_id is null

//Listando os produtos sem estoque
select * 
from products p
left join stocks s on p.product_id = s.product_id
where s.product_id is null

//Agrupando a quantidade de vendas de uma determinada marca por loja
select b.brand_name, s.store_name, count(o.order_id) QTDE_VENDAS, sum(oi.quantity) QTDE_ITENS_VENDIDOS 
from orders o
join order_items oi on o.order_id = oi.order_id
join stores s on o.store_id = s.store_id
join product p on oi.product_id = p.product_id
join brands b on p.brand_id = b.brand_id
group by b.brand_name, s.store_name

//Listando funcionários não relacionados a um pedido.
select * from staff st
left join orders o on st.staff_id = o.staff_id
where o.order_id is null

