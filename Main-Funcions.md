# Main Functions:

### p(text='',rep=None,end='\n')
p is print!
But because we use it a lot, we've decided to make it one letter.
```python
>>> p('Hello World')
Hello World!
```
<br>

### repeat(function,times)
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

### read(file)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This can help you to read your file faster.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Returns Content of the File.
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Shorthand for :
```python
# With rx7 module:
content= read('file.txt')

# With Simple Python Syntax:
open_file= open('file.txt')
content= open_file.read()
open_file.close()
```
<br>`file.txt`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Hello. I'm Learning Python.<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Python Can be More Simple with rx7 Module*
```python
>>> read('file.txt')
'''Hello. I am Learning Python.
Python Can be More Simple with rx7 Module'''
```
<br>

### write(file,content='',mode='replace',start='')
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; You can Write Whatever You Want To Your File With write Function.
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file:&nbsp;&nbsp;&nbsp;File you want to change its content.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;content:&nbsp;&nbsp;&nbsp;Content you want to add to file.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mode:&nbsp;&nbsp;&nbsp;Type of writing method. 'continue' for add content to end of the file.   'replace' for overwriting  to file content.
<br>`file.txt`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Hello. I'm Learning Python.<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Python Can be More Simple with rx7 Module*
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
<br>
### wait(seconds)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Stops Execution For seconds.

