> Cada subsistema possui uma validação do perfil do usuário atualmente logado com um método estático correspondente na Model User.php

***

Atualmente implementados:

* **public static function verify_login()** <br>
**Exemplo:**
             `$app->get('/checkout', function(){`
             `User::verify_login();`<br>
             `[...]`    
**Arquivo:** route_site_cart.php
    
* **public static function verify_admin_login()**<br>
   **Exemplo:**
            ` $app->get('/admin/products/all',function(){`
             `User::verify_admin_login();`
             `[...] `<br>
   **Arquivo:** route_crud_products.php


