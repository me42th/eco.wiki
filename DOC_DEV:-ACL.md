> Cada subsistema possui uma validação do perfil do usuário atualmente logado com um método estático correspondente na Model User.php

***

Atualmente implementados:

* **public static function verify_login()** <br><br>
**Arquivo:** route_site_cart.php<br>
**Exemplo:**<br>
             `$app->get('/checkout', function(){`<br>
             `User::verify_login();`<br>
             `[...]`<br>    
    
* **public static function verify_admin_login()**<br><br>
**Arquivo:** route_crud_products.php<br>   
**Exemplo:**<br>
            ` $app->get('/admin/products/all',function(){`<br>
             `User::verify_admin_login();`<br>
             `[...] `<br>
   


