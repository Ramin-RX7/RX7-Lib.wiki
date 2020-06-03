# Main Functions:

###p(text='',rep=None,end='\n')
p is print!
But because we use it a lot, we've decided to make it one letter.
```python
>>> p('Hello World')
Hello World!
```
<br>

###repeat(function,times)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Use this function if you want to repeat a function.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **TODO**:&nbsp; Make it be able to get functions with parameter.
```python
def print_hello():
     print('Hello!')
repeat(print_hello,3)

# Hello!
# Hello!
# Hello!
```
<br>

### rev(object)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reverse an object. (Even Integers and floats)
```python
>>> rev('jack')
kcaj
>>> reverse(['jack','harry','bob'])
['bob','harry','jack']
>>> rev(1234)
4321
```
<br>
###

