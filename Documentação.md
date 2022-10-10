# Seja bem vindo a nossa documentação oficial
# Confira todas as rotas:

# Rota ```/categories```

## POST ```/categories```
### Criação de categorias
### request
### body
```JSON
{
"name": "bebidas"
}

```

### response
```json
{
"message": "category created",
"category": {"name": "bebidas"}
}

```
## GET ```/categories```
### Lista todas as categorias
### response
```json
[
	{
		"id": "1",
		"name": "Eletronicos"
	},
	{
		"id": "2",
		"name": "Bebidas"
	}
]

```

## GET```/categories/:id```
### Retorna os dados de uma categoria por seu id

### response
```json
{
	"id": "1",
	"name": "Eletronicos"
}

```

## PATCH```/categories/:id```
### Atualiza os dados de uma categoria por id
### request
### body
```JSON
{
"name": "bebidas editada"
}

```

### response
```json
{
	"message": "categoria atualizada",
	"category": {
		"id": "1",
		"name": "bebidas editada"
	}
}

```

## DELETE```/categories/:id```
### Deleta uma categoria

### response
### Status 200
no content

```

# Rota ```/products```

## POST ```/products```
### Criação de produto (category_id pode ser null)
### request
### body
```JSON
{
	"name": "Agua",
	"price": "2.50",
	"category_id": 1
}

```

### response
```json
{
	"message": "criado com sucesso",
	"product": {
		"id": "92cf7711-063e-434a-b162-8eeab9c94fbe",
		"name": "Agua",
		"price": "2.50",
		"category_id": 1
	}
}

```

## GET```/products```
### Lista todos os produtos

### response
```json
[
	{
		"id": "2ca8ae33-f86e-4ca3-a0a1-a2bab6d9dede",
		"name": "Agua",
		"price": "2.50",
		"category_id": 2
	},
	{
		"id": "919ed221-5d86-4a83-8109-c332765d4571",
		"name": "Agua com gás",
		"price": "3.50",
		"category_id": 2
	}
]

```

## GET```/products/:id```
### Retorna os dados de um produto

### response
```json
{
	"id": "2ca8ae33-f86e-4ca3-a0a1-a2bab6d9dede",
	"name": "Agua",
	"price": "2.50",
	"category_id": 2
}

```

## PATCH```/products/:id```
### Atualiza os dados de um produto (é possivel atualizar apenas algumas chaves especificas)
### request
### body
```JSON
{
	"name": "Agua com gás editado",
	"price": "3.80"
}

```

### response
```json
{
	"message": "produto atualizado",
	"product": {
		"id": "919ed221-5d86-4a83-8109-c332765d4571",
		"name": "Agua com gás editado",
		"price": "3.80",
		"category_id": 2
	}
}

```

## DELETE```/products/:id```
### Deleta um produto
### request
### response
### Status 200
no content

```

## GET```/products/category/:id```
### Retorna os produtos pertencentes a category dona do id

### response
```json
[
	{
		"name": "Agua",
		"price": "2.50",
		"category": "Bebidas"
	},
	{
		"name": "Agua com gás editado",
		"price": "3.80",
		"category": "Bebidas"
	}
]

```