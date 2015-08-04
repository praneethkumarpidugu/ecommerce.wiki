
If you would like to test out the instance results of different object instances while testing you could use the django shell environment where you could create the instances of the objects directly while testing. Lets play around a bit in the shell environment

Open the django shell environment with the following procedure:

```shell
python manage.py shell
```
If you have manually create the any model objects in the admin UI interface environment then you would probably see the instances of all the objects in the shell environment with the following procedure:

```shell
>>>from products.models import Product
>>>Product.objects.all()
```
Lets print out the results of the model objects in the following way

```shell
>>>products = Product.objects.all()
>>>for product in products:
... print product.title
```
In the above you would see the all the title instances you have created so far.

If you would like to test around by adding the new instance to any of the class object in the models:
```shell
>>>Product.objects.create(title='Some Title', price=39.99, slug='some-title')
```
If you create the the same values for all the parameters say for example 10 times you would most probably see the different instances by their id values.
Lets play around a bit with printing out the id values.

```shell
>>>products = Product.objects.all()
>>>for item in products:
... print item.title
... print item.id
... print item.price
...
```
Hope you got redundant results...okay if you create a new instance for the model class again what is the id value ?
```shell
>>>new_item = Product()
>>>new_item.id
```
you won't see any id value as we have not assigned any values for not even one variable instance of the class object.
>>>new_item.title = "This is the title"
>>>new_item.price = 49.99
>>>new_item.slug = "abc-slug"
>>>new_item.save()
```
now the new instance has been perfectly saved in the db. You could retrieve its id now:

```shell
>>>new_item.id
```
come out of the shell environment if you are using mac "command+X" or other debian machine like Linux Mint 17 in my case use "CTRL+Z".
If you would like test around only the price and play around with its instance values...then we will include a function to return only the price of the model class object by:

models.py
```python
................
...............
def __unicode__(self):
 return self.title

def get_price(self):
 return self.price
```
open the shell environment again

```shell
python manage.py shell
```
create a new instance for the Product class in the models.py:

```shell
all_products = Product.objects.all()
```
count the number of the instances using two procedural approach:
```shell
>>>all_products.count()
>>>len(all_products)
```
Here is the time to test only the price variables.

```shell
>>>for item in all_products:
... item.get_price()
```
there are very good ways to play around the instance by incrementing or multiplying the price values or taking average before testing in the virtual environment like below:

```shell
>>>for item in all_products:
... item.get_price() * 10
...
```

This is just the basic approach and you create beautiful test approaches by creating a seperate testcases scenario in your app for more modular approach.