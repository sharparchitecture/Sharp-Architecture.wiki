# Simple CRUD Application

## Deploy Sharp Architecture with Templify

Download and install [Templify] (http://opensource.endjin.com/templify/). Make sure to install the latest Sharp Architecture package by going to the Sharp Architecture "Downloads" page and downloading the Templify zip. Extra the contents and run the *.cmd file to install the package.

Next, select the folder you wish to deploy Sharp Architecture. In our case, let's create a folder and name the project, IceCreamYouScreamCorp. After Templify has finished deploying the package, go ahead and launch the project in Visual Studio.

## Prep your database environment

Before we start we'll need to wire up NHibernate to your database. If you have not already done so, create a database. Let's assume you have SQLExpress running on your local machine and you've created a database called IceCreamDb.

Sharp uses convention over configuration, so as long as we name our tables a certain way, FluentNhibernate will wire them up for us. If you need to tweak these settings to match your naming conventions, do so in the Infrastructure project under NHibernateMaps.

- Create a table named Products
- Create a column titled "Id" as int
- Create a column titled "Name" as nvarchar(100)

## Create your first entity

Let's jump back over to our Visual Studio solution. Navigate to your Domain project and define a class called Product that inherits from Entity. All domain objects that are persisted in Sharp inherit from this base class. Entity does many things, but for the purposes of this example we only care about the fact that:

- The property Id is already set for us.
- We are now inheriting a ValidatableObject, which gives us the IsValid() method.

Due to NHibernate, all properties must be marked virtual. We'll only have one property for this class, a string titled Name. When you're done, your class should look like this:

    namespace IceCreamYouScreamCorp.Domain
    {
        using System;
        using System.ComponentModel.DataAnnotations;
    
        using SharpArch.Domain.DomainModel;
    
        public class Product : Entity
        {
            [Required(ErrorMessage = "Must have a clever name!")]
            public virtual string Name { get; set; }
        }
    }

## Configure NHibernate.config

Before we go any further, navigate to your Mvc project and find NHibernate.config. I'm assuming you're running a local instance of SQL Express with a database named IceCreamDb. You'll need to figure out your own connection string, but once you do, find the "connection.connection_string" tags:

    <property name="connection.connection_string">Server=localhost\SQLEXPRESS;Initial Catalog=IceCreamDb;Integrated Security=SSPI;</property>

## Create a Controller

Create a controller in your controllers folder named ProductsController.

> NB: In this example we're injecting repositories into our controllers. This is not recommended best practice. Please see the Cookbook example for abstracting this to your Tasks layer. I think for the purposes of this example, it is much more clear to inject the Repository.

> NB + 1: Sharp Architecture uses dependency injection, the "Don't call us, we'll call you," principle. Dependency injection is a bit out of the scope of the article. If this is new to you, I highly recommend looking at [Martin Fowler's article](http://martinfowler.com/articles/injection.html).

One of the great things about Sharp Architecture is that it has created a generic repository for you. Generally there's no need to worry about the NHibernate session, or creating a specific repository each time you need to talk to your database. As such, let's create a local field, `private readonly INHibernateRepository<Product> productRepository;` and inject it into our controller:

    public ProductsController(INHibernateRepository<Product> productRepository)
    {
       this.productRepository = productRepository;
    }

## Create ActionResults for our Crud Operations

Now we're all setup let's we'll need to do the following things:

- Return a list of all products
- Return a single product
- Update a single product

Returning all products on the `Index` ActionResult:

    public ActionResult Index()
    {
       var products = productRepository.GetAll();
       return View(products);
    }

Return a single product and display it on an editable form:

    [HttpGet]
    public ActionResult Update(int? id)
    {
        if (id == null)
        {
            return this.RedirectToAction("Index");
        }

        var product = this.productRepository.Get(id.Value);
        return View(product);
    }

Post the result, return the object if it is invalid:

        [Transaction]
        [ValidateAntiForgeryToken]
        [HttpPost]
        public ActionResult Update(Product product)
        {
            if (ModelState.IsValid && product.IsValid())
            {
                this.productRepository.SaveOrUpdate(product)
                return this.RedirectToAction("Index");
            }

            return View(product);
        }

## Add the views
Now all we have to do is create our views for each action. Once this is complete, you can run the application to see it in action.

# Simple CRUD Application

## Deploy Sharp Architecture with Templify

Download and install [Templify] (http://opensource.endjin.com/templify/). Make sure to install the latest Sharp Architecture package by going to the Sharp Architecture "Downloads" page and downloading the Templify zip. Extra the contents and run the *.cmd file to install the package.

Next, select the folder you wish to deploy Sharp Architecture. In our case, let's create a folder and name the project, IceCreamYouScreamCorp. After Templify has finished deploying the package, go ahead and launch the project in Visual Studio.

## Prep your database environment

Before we start we'll need to wire up NHibernate to your database. If you have not already done so, create a database. Let's assume you have SQLExpress running on your local machine and you've created a database called IceCreamDb.

Sharp uses convention over configuration, so as long as we name our tables a certain way, FluentNhibernate will wire them up for us. If you need to tweak these settings to match your naming conventions, do so in the Infrastructure project under NHibernateMaps.

- Create a table named Products
- Create a column titled "Id" as int
- Create a column titled "Name" as nvarchar(100)

## Create your first entity

Let's jump back over to our Visual Studio solution. Navigate to your Domain project and define a class called Product that inherits from Entity. All domain objects that are persisted in Sharp inherit from this base class. Entity does many things, but for the purposes of this example we only care about the fact that:

- The property Id is already set for us.
- We are now inheriting a ValidatableObject, which gives us the IsValid() method.

Due to NHibernate, all properties must be marked virtual. We'll only have one property for this class, a string titled Name. When you're done, your class should look like this:

    namespace IceCreamYouScreamCorp.Domain
    {
        using System;
        using System.ComponentModel.DataAnnotations;
    
        using SharpArch.Domain.DomainModel;
    
        public class Product : Entity
        {
            [Required(ErrorMessage = "Must have a clever name!")]
            public virtual string Name { get; set; }
        }
    }

## Configure NHibernate.config

Before we go any further, navigate to your Mvc project and find NHibernate.config. I'm assuming you're running a local instance of SQL Express with a database named IceCreamDb. You'll need to figure out your own connection string, but once you do, find the "connection.connection_string" tags:

    <property name="connection.connection_string">Server=localhost\SQLEXPRESS;Initial Catalog=IceCreamDb;Integrated Security=SSPI;</property>

## Create a Controller

Create a controller in your controllers folder named ProductsController.

> NB: In this example we're injecting repositories into our controllers. This is not recommended best practice. Please see the Cookbook example for abstracting this to your Tasks layer. I think for the purposes of this example, it is much more clear to inject the Repository.

> NB + 1: Sharp Architecture uses dependency injection, the "Don't call us, we'll call you," principle. Dependency injection is a bit out of the scope of the article. If this is new to you, I highly recommend looking at [Martin Fowler's article](http://martinfowler.com/articles/injection.html).

One of the great things about Sharp Architecture is that it has created a generic repository for you. Generally there's no need to worry about the NHibernate session, or creating a specific repository each time you need to talk to your database. As such, let's create a local field, `private readonly INHibernateRepository<Product> productRepository;` and inject it into our controller:

    public ProductsController(INHibernateRepository<Product> productRepository)
    {
       this.productRepository = productRepository;
    }

## Create ActionResults for our Crud Operations

Now we're all setup let's we'll need to do the following things:

- Return a list of all products
- Return a single product
- Update a single product

Returning all products on the `Index` ActionResult:

    public ActionResult Index()
    {
       var products = productRepository.GetAll();
       return View(products);
    }

Return a single product and display it on an editable form:

    [HttpGet]
    public ActionResult Update(int? id)
    {
        if (id == null)
        {
            return this.RedirectToAction("Index");
        }

        var product = this.productRepository.Get(id.Value);
        return View(product);
    }

Post the result, return the object if it is invalid:

        [Transaction]
        [ValidateAntiForgeryToken]
        [HttpPost]
        public ActionResult Update(Product product)
        {
            if (ModelState.IsValid && product.IsValid())
            {
                this.productRepository.SaveOrUpdate(product)
                return this.RedirectToAction("Index");
            }

            return View(product);
        }

## Add the views
Now all we have to do is create our views for each action. Once this is complete, you can run the application to see it in action.

index.cshtml:
    
    @model IEnumerable<IceCreamYouScreamCorp.Domain.Product>

    @{
        ViewBag.Title = "Index";
    }

    <h2>Index</h2>

    <p>
        @Html.ActionLink("Create New", "Create")
    </p>
    <table>
        <tr>
            <th>
                Name
            </th>
            <th></th>
        </tr>

    @foreach (var item in Model) {
        <tr>
            <td>
                @Html.DisplayFor(modelItem => item.Name)
            </td>
            <td>
            @Html.ActionLink("Edit", "Update", new { id=item.Id })
            </td>
        </tr>
    }
    </table>

update.cshtml:
    
    @model IceCreamYouScreamCorp.Domain.Product
    
    @{
        ViewBag.Title = "Update";
    }
    
    <h2>Update</h2>
    
    <script src="@Url.Content("~/Scripts/jquery.validate.min.js")" type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery.validate.unobtrusive.min.js")" type="text/javascript"></script>
    
    @using (Html.BeginForm()) {
    @Html.ValidationSummary(true)
    <fieldset>
            <legend>Product</legend>

            <div class="editor-label">
                @Html.LabelFor(model => model.Name)
            </div>
            <div class="editor-field">
                @Html.EditorFor(model => model.Name)
                @Html.ValidationMessageFor(model => model.Name)
            </div>
    
            @Html.HiddenFor(model => model.Id)
    
            <p>
                <input type="submit" value="Save" />
            </p>
        </fieldset>
    
        @Html.AntiForgeryToken()
    }
    
    <div>
        @Html.ActionLink("Back to List", "Index")
    </div>

## Done!

We've achieved the basics of a CRUD operation, without touching on TDD or some other best practices, but this should get you going very quickly on using Sharp Architecture in your project.

## Done!

We've achieved the basics of a CRUD operation, without touching on TDD or some other best practices, but this should get you going very quickly on using Sharp Architecture in your project.