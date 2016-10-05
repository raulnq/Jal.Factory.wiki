#Default implementation

I only suggest to use this implementation on simple apps.

Create an instance of the locator

    var locator = new ServiceLocator();

Register your services, it's mandatory name the service with the full name of the class

    locator.Register(typeof(IDoSomething), new DoSomething(), typeof(DoSomething).FullName);

Create a class to setup the Jal.Factory library

    public class ObjectFactoryConfigurationSource : AbstractObjectFactoryConfigurationSource
    {
        public ObjectFactoryConfigurationSource()
        {
            For<Customer, IDoSomething>().Create<DoSomething>().When(x => x.Age > 18);
        }
    }
 
Create an instance of the factory

	var factory = ObjectFactory.Builder.UseLocator(locator).UseConfigurationSource(new IObjectFactoryConfigurationSource[]{ new ObjectFactoryConfigurationSource() }).Create;
    
Use the factory

    var customer = new Customer(){Age = 25};

    var services = factory.Create<Customer, IDoSomething>(customer);