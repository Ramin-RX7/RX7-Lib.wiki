### p(text='',rep=None,end='\n')
p is print!
But because we use it a lot, we've decided to make it one letter.
```python
>>> p('Hello World')
Hello World!
```
<br />


### repeat(function,times)

> Use this function if you want to repeat a function.
> (**TODO**: Make it be able to get functions with parameter.)

```python
>>> def print_hello():
...   print('Hello!')
>>> repeat(print_hello,3)
Hello!
Hello!
Hello!
```
<br />


### rev(object)  (*Removed since v2.4*)

> Reverse an object. (Even Integers and floats)

```python
>>> rev('jack')
kcaj
>>> reverse(['jack','harry','bob'])
['bob','harry','jack']
>>> rev(1234)
4321
```
<br />


### read(file)

> This can help you to read your file faster. Returns Content of the File.

```python
# Normal Python Usage:
open_file = open('file.txt','r')
content = open_file.read()
open_file.close()
# or
with open('file.txt','r') as f:
  content = f.read()

# rx7 method:
content = read('file.txt')
```
<br>`file.txt`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Hello. I'm Learning Python.<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Python Can be More Simple with rx7 Module*
```python
>>> read('file.txt')
'''Hello. I am Learning Python.
Python Can be More Simple with rx7 Module'''
```
<br />


### write(file,content='',mode='replace',start='')

> Write Text to your files.

**Parameters:**
 - file: File you want to change its content.<br>
 - content: Content you want to add to file.<br>
 - mode: Type of writing method. 'continue' for add content to end of the file.   'replace' for overwriting  to file content.

#### "`file.txt`"<br>

> *Hello. I'm Learning Python.<br />Python Can be More Simple with rx7 Module*

```python
# mode='replace'
>>> write('file.txt',content='This is new Content with Replace',mode='replace')
>>> read('file.txt')
This is new Content with Replace

# mode='continue'
>>> write('file.txt',content='This is 2nd Content without Replace',mode='continue')
>>> read('file.txt')
This is new Content with ReplaceThis is 2nd Content without Replace

# start = '\n'
>>> write('file.txt',content='This is 3rd Content with new line',mode='continue',start='\n')
>>> read('file.txt')
This is new Content with ReplaceThis is 2nd Content without Replace
This is 3rd Content with new line

# Also you can write this function easier without parameters name:
#     write('file.txt','This is 3rd Content with new line','continue','\n')
```
<br />


### wait(seconds)
  *(also `sleep`)*
> Pauses Execution for given duration (in seconds).
```python
>>> wait(5)  # Nothing happens for 5 seconds
>>> 
```
<br />


### cls()
  *(also `clear`)*

> Clears terminal output
```python

```
<br />


### wait_for(button)
> Wait for button (on keyboard/mouse) to be pressed
```python

```
<br />


### call_later(function, *args, delay=0.001)
> calls the function `function` with given arguments in `args` after `delay` seconds
```python
>>> def f(): print("Hello")
>>> call_later(f,delay=3)
>>> for i in range(4):
...     print(i)
...     sleep(1)
...
1
2
3
Hello
4
```
<br />


### convert_bytes(nom)
> convert given `nom` from byte to idiomatic byte unit.
```python
>>> convert_bytes(6000)
'5.9 KB'
>>> convert_bytes(80000)
'78.1 KB'
```
<br />


