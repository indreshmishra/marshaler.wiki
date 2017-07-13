Let say, we have following python classes  
`
class Address(CommonObject):

    def __init__(self):
        self.address =None
        self.state = None
        self.city = None
        self.country = None

class User(CommonObject):

    def __init__(self, address:Address=None):
        self.name=None
        self.contact_number=None
        self.address:Address = address
`
User class contains a field, whose type we want to be Address. So we need to put a variable in __init__ method with same name as method parameters having expected Type declared. 

So let say we have a json string as following  

`
st = '{"name":"User1","address":{"address":"test address","state":"NY","country":"US"}}'

`

Do following import
from rwork.marshaler import CommonObject

Make your Model classes subclasses of CommonObject  

`
u = User()
u.load_deep_json(st)

`

