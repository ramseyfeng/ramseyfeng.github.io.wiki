### Get - /api/tasks

fetch tasks for current user

 - params
    userId

 - Response
    
    ```
    [{
        id, name, type?, points, status
    }, ...]
   ```

### Get /api/products?

 - params
    userId

 - Response
    
    ```
    [{
        id, name, short_desc, points
    }, ...]
   ```

### Get /api/products/:productId

 - params
    productId

 - Response
    
    ```
    {
        id, name,  short_desc, long_description, points, 
        snapshots: [
            {
                img_url
            }
        ]
    }
   ```

### Get /api/addresses

 - params
    userId

 - Response
    
    ```
    [{
        userId, addr_name, addr_detail, mobile
    }]
   ```

### Post /api/address

 - params
    userId, addr_name, addr_detail, mobile

- Response

```
    TD address_id?
```


### Get /api/order

 - params
    userId

 - Response
    
    ```
    [
        {
            date, quantity, product_name, product_id, product_img_url, product_points,status
        },
        ...
    ]
   ```

### Get /api/orders/:order_id

 - params
    order_id

 - Response
    
    ```
    {
        id,
        order_number,
    	delivery_method, 
    	date,
    	status,
    	[{
    	    quantity, product_name, product_id, product_img_url, product_points
    	},
    	...
    	] 
    }
   ```

### Post /api/orders/

 - params
    userId, address_id, [{product_id, quantity}]


 - Response
    TD - order_id
