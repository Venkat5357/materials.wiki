Mockito:
* easiest way of creating and using mocks is via the @Mock and @InjectMocks annotations. 
@Mock - will create a mock for the class used to define the field and the second one will try to inject said created mocks into the annotated mock.
* you need to call MockitoAnnotations.initMocks(this)
* @Spy that lets you create a partial mock (use most of the original object’s behavior but mock only a portion of it).

*For mocking method calls, you can use Mockito.when(mock.method(args)).thenReturn(value).Note that you can’t mock void returning methods with this syntax.
* For verifying calls to a mock you can use Mockito.verify(mock).method(args) 

 
* PowerMock is an extension to Mockito that allows mocking of static methods, constructors, final classes and methods, private methods, removal of static initializers and more