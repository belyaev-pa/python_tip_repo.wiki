Не используйте конструкцию :
----------------------------
``` python
  try:
  some_function()
  # здесь огромное количество кода...
except Exception:
  do_smth()
```
без явно на то необходимости, чаще всего вам прийдется отлавливать 
конкретное исключение, например:
``` python
try:
  some_var = some_dict['some_key']
except KeyError:
  some_dict['some_key'] = 'some value'
```
это позволит избежать ошибок при отладке, а так же ваш код будет более понятен
На данный момент мне удалось найти 2 случая, когда реально нужно отлавливать Exception:

1. при реализации демона на python, нужно выводить трейсбек в сислог, что бы понять почему ваш демон упал (приведу код для python2):
``` python
  try:
    self.run()
  except Exception as err:
    syslog.syslog(syslog.LOG_ERR, 
                  'Произошла ошибка при вызове функции run демона. Traceback:')
    syslog.syslog(syslog.LOG_ERR, '-' * 100)
    ex_type, ex, tb = sys.exc_info()    
    for obj in traceback.extract_tb(tb):
      syslog.syslog(syslog.LOG_ERR, 
                    'Файл: {}, строка: {}, вызов: {}'.format(obj[0], obj[1], obj[2]))
      syslog.syslog(syslog.LOG_ERR, '----->>>  {}'.format(obj[3]))
    syslog.syslog(syslog.LOG_ERR, 'Ошибка: {}.'.format(err))
    syslog.syslog(syslog.LOG_ERR, '-' * 100)
  ```
в python 3 нет необходимости вызывать sys.exc_info() для получения объекта traceback 
  объект traceback включен в экземпляр объекта exception, поэтому его можно получить так:
``` python
  tb = err.__traceback__
  ```
а записать его можно так: 
  ``` python
  raise Exception("Произошла ошибка").with_traceback(traceback_obj)
  ```
2. второй кейс, при проектировании Rest API , 
во вьюхе при выполнении логики нужно отлавливать 
любой fuck up кода и вызывать отправлять ответ серверу с кодом ошибки

не используйте в качестве родителя для своих исключений BaseException
----------------------------------------------------------------------
для этого используется Exception, вот по этой причине:
[иерархия исключений](https://docs.python.org/3.7/library/exceptions.html#exception-hierarchy)
пример потенциальной ошибки:
``` python
try:
    import sys
    sys.exit()
except BaseException:
    print ('Haha, but No!')
# свое исключение стоит создавать так:
class MyException(Exception): pass
```
но бывают исключения: например в реализации драйвера cx_Oracle для python все исключения унаследованны от BaseException, и можно потратить кучу времени, на то что бы найти в чем же проблема.

О том, что каждый волен писать так, как ему угодно забывать ну нужно.