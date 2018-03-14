
<html>

<head>
<title>javabi-codegenerator</title>
<meta charset="utf-8">
<meta http-equiv="X-UA-Compatibile" content="IE=edge">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="css/bootstrap-3.3.5.min.css">
<link rel="stylesheet" href="css/javabi.css">
<script src="javascript/jquery-1.11.3.min.js"></script>
<script src="javascript/bootstrap-3.3.5.min.js"></script>
<script src="javascript/javabi.js"></script>
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-8478710-1', 'auto');
  ga('send', 'pageview');

</script>
</head>


<body>

<nav class="navbar navbar-default navbar-fixed-top">
	<div class="container">
		<div class="navbar-header"><a class="navbar-brand" href="index.html">Javabi</a></div>
		<div id="navbar" class="navbar-collapse collapse">
			<ul class="nav navbar-nav">
				<li id="nav-element-li-0" class="active"><a href="#">Code Generator</a></li>
				<li id="nav-element-li-1"><a class="nav-element-item">Download</a></li>
				<li id="nav-element-li-2"><a class="nav-element-item">Quick Start</a></li>
				<li id="nav-element-li-3"><a class="nav-element-item">Generated Types</a></li>
			</ul>
		</div>
	</div>
</nav>

<div class="container">
	<h2>Javabi Code Generator <small>generate common types</small></h2>
	<span class="label label-primary">Java</span>
	<span class="label label-success">Code Generation</span>
	<span class="label label-warning">Beans</span>
	<span class="label label-danger">Persistence</span>

	<h3 class="page-header">Code Generation</h3>
	<p>Code generation is a technique increasingly common in software development. This particular API is quite extensive, but currently only generates Java code.
	It would be relatively straight forward, if somewhat time consuming, to add support for any object oriented language.</p>

	<h3 id="nav-element-1" class="page-header link-offset">Downloads</h3>
	<p>The library is very small, click on one of the following links to download the code.</p>
	<ul>
	<li><span class="glyphicon glyphicon-floppy-save"></span> <a href="jars/javabi-codegenerator-1.3.jar">Binary Download (gzipped tar)</a></li>
	<li><span class="glyphicon glyphicon-floppy-save"></span> <a href="jars/javabi-codegenerator-1.3-src.jar">Source Download (gzipped tar)</a></li>
	</ul>

	<h3 id="nav-element-2" class="page-header link-offset">Quick Start</h3>
	<p>Welcome to the quick start guide. There are three steps to generating code:</p>
	<ol>
	<li>Writing the setup file</li>
	<li>Writing the source files</li>
	<li>Running the code generator</li>
	</ol>

	<h4>The Setup File</h4>
	<p>The first step is to write a setup file. You only write one per code generator. The purpose of this file is to:</p>
	<ul>
	<li>Specify all code generation source files (xml)</li>
	<li>Specify the target directories for the generated code</li>
	</ul>
	
<pre>
&lt;Setup>

	&lt;Source name="user.xml" type="RESOURCE" />
	&lt;Source name="data.xml" type="RESOURCE" />
	
	&lt;Target name="USER" directory="target/test/java/user" />
	&lt;Target name="DATA" directory="target/test/java/data" />

&lt;/Setup></pre>

	<p>The source files contain the generated code definitions. They are read as FILE or RESOURCE in the usual way.</p>
	<p>The target directories are possible destinations for generated code. Each source file specifies the target to use (by its name).</p>

	<h4>The Source Files</h4>
	<p>The source files are xml files containing any number of bean, enum, interface, etc... definitions as you wish. The definitions are loaded in such a way
	that the order they reference each other does not matter, even between separate source files.</p>
	<p>The root element in each xml file is called <code>Model</code>, and has the following attributes:</p>
	<ul>
	<li>The <code>id</code> attribute associates a unique id with each object generated, and should be significantly different in each source file</li>
	<li>The <code>package</code> attribute is applied to all definitions in the file</li>
	<li>The <code>target</code> attribute must reference a target named in the setup file, and specifies the directory to write code to</li>
	</ul>

<pre>
&lt;Model id="2000" package="com.generated.data" target="DATA">

	... beans, enums, interfaces, etc ...

&lt;/Model>
</pre>

	<h4>Running the Code Generator</h4>
	<p>Running the code generator is a short piece of code. It requires just two arguments, the setup file and an <code>ExecutorService</code>.
	The generator can perform a number of operations in parallel, so it is worth providing a degree of concurrency.</p>
	
<pre>
ISetup setup = new SimpleResourceReader().read("setup.xml", Setup.class);
ExecutorSerivce service = Executors.newFixedThreadPool(10);

JavaModelGenerator generator = new JavaModelGenerator(setup, service);
generator.generate();</pre>

	<h3 id="nav-element-3" class="page-header link-offset">Generated Types</h3>
	<p>The following types can be generated by this API:</p>
	<ul>
	<li><a href="#beans">Beans</a> - plain old java objects</li>
	<li><a href="#enums">Enums</a> - enum objects, with support for simple fields</li>
	<li><a href="#interfaces">Interfaces</a> - standard interfaces</li>
	<li><a href="#aliases">Aliases</a> - alias fully qualified class names to simple names for clarity</li>
	<li><a href="#validators">Validators</a> - provide validation for arguments and fields</li>
	<li><a href="#comparators">Comparators</a> - generate comparators to compare one object to another</li>
	<li><a href="#adaptors">Adaptors</a> - generate adaptors to copy one object to another</li>
	<li><a href="#executablebeans">Executable Beans</a> - beans that represent remote methods</li>
	<li><a href="#datastores">Data Stores</a> - database and memory storage and access</li>
	</ul>

	<p>There are a few important notes regarding the usage of this API:</p>
	<ul>
	<li><a href="#generics">Generics</a> - simple usage of generics is fully supported</li>
	<li><a href="#naming">Naming</a> - all types and aliases must be uniquely named</li>
	</ul>

	<h3 id="beans" class="page-header link-offset">Beans</h3>
	
	<h4>A Basic Bean</h4>
	<p>The bean is a simple object with fields, contructors, getters and setters.</p>

<code>XML Source</code>
<pre>
&lt;Bean name="Person">
	&lt;Field name="name" type="String" />
	&lt;Field name="dateOfBirth" type="Date" />
&lt;/Bean>
</pre>

<code>Generated Code</code>
<pre>
public class Person implements IPerson {
	
   private String name = null;
   private Date dateOfBirth = null;
   
   public Person() {
   }

   public Person(String name, Date dateOfBirth) {
      setName(name);
      setDateOfBirth(dateOfBirth);
   }

   public Person(IPerson clone) {
      setName(clone.getName());
      setDateOfBirth(clone.getDateOfBirth());
   }

   public String getName() {
      return name;
   }

   public Date getDateOfBirth() {
      return dateOfBirth;
   }

   public void setName(String name) {
      this.name = name;
   }

   public void setDateOfBirth(Date dateOfBirth) {
      this.dateOfBirth = dateOfBirth
   }
}
</pre>


<h4>Equals, HashCode & ToString</h4>
<p>All beans also contain a simple implementation of the <code>equals()</code>, <code>hashCode()</code> and <code>toString()</code> methods.</p>

<code>Generated Code</code>
<pre>
@Override
public int hashCode() {
   HashCodeBuilder builder = new HashCodeBuilder();
   builder.append(getName());
   builder.append(getDateOfBirth());
   return builder.toHashCode();
}

@Override
public boolean equals(Object object) {
   if (object == this) {
      return true;
   }
   if (!this.getClass().equals(object.getClass())) {
      return false;
   }
   IPerson compare = (IPerson) object;
   EqualsBuilder builder = new EqualsBuilder();
   builder.append(this.getName(), compare.getName());
   builder.append(this.getDateOfBirth(), compare.getDateOfBirth());
   return builder.isEquals();
}

@Override
public String toString() {
   ToStringBuilder builder = new new ToStringBuilder(this, ToStringStyle.SHORT_PREFIX_STYLE);
   builder.append(getName());
   builder.append(getDateOfBirth());
   return builder.toString();
} 
</pre>


<h4>A Comparable Bean</h4>
<p>By default the bean will be made Comparable - adding a <code>compareTo()</code> method.</p>

<code>Generated Code</code>
<pre>
@Override
public int compareTo(IPerson compare) {
   CompareToBuilder builder = new CompareToBuilder();
   builder.append(this.getName(), compare.getName());
   builder.append(this.getDateOfBirth(), compare.getDateOfBirth());
   return builder.toComparison();
}
</pre>


<p>Disable comparable by adding an attribute.</p>
<code>XML Source</code>
<pre>
&lt;Bean name="Person" comparable="false">
   ...
&lt;/Bean></pre>


<h4>An Immutable Bean</h4>
<p>The bean can be made immutable by adding the attribute <code>immutable="true"</code>. All fields are final and only set from constructors.
Setters are generated and return a copy of the object with the setter field modified. Just add the immutable attribute to make a bean immutable!</p>
<code>XML Source</code>
<pre>
&lt;Bean name="Person" comparable="false">
   &lt;Field name="name" type="String" />
   &lt;Field name="dateOfBirth" type="Date" />
&lt;/Bean></pre>

<code>Generated Code</code>
<pre>
public class Person implements IPerson {

   private final String name;
   private final Date dateOfBirth;

   public Person(String name, Date dateOfBirth) {
      this.name = name;
      this.dateOfBirth = dateOfBirth;
   }

   public Person(IPerson clone) {
      this.name = clone.getName();
      this.dateOfBirth = clone.getDateOfBirth();
   }

   public String getName() {
      return name;
   }

   public Date getDateOfBirth() {
      return dateOfBirth;
   }
}
</pre>

<h4>Implementing Interfaces</h4>
<p>The bean can implement any number of interfaces. The generator does its best to match method signatures and generates a stub method for any
that are not already part of the bean. Add the extends element to extend a class or implement an interface.</p>

<pre>
&lt;Bean name="Person">
   &lt;Extends type="INamedPerson" />
   &lt;Field name="name" type="String" />
   &lt;Field name="dateOfBirth" type="Date" />
&lt;/Bean>

&lt;Interface name="INamedPerson">
   &lt;Method name="getName" returnType="String" />
&lt;/Interface></pre>


<h3 id="enums" class="page-header link-offset">Enums</h3>

<h4>A Basic Enum</h4>
<p>An enum is a basic type that provides a strictly defined set of enumerated values.</p>
<p>The following is a simple example of an enum representing the various HTTP methods:</p>

<code>XML Source</code>
<pre>
&lt;Enum name="HttpMethod">
   &lt;Constant name="GET" />
   &lt;Constant name="POST" />
   &lt;Constant name="OPTIONS" />
   &lt;Constant name="HEAD" />
   &lt;Constant name="PUT" />
   &lt;Constant name="DELETE" />
   &lt;Constant name="TRACE" />
   &lt;Constant name="CONNECT" />
   &lt;Constant name="PATCH" />
&lt;/Enum></pre>

<code>Generated Code</code>
<pre>
public enum HttpMethod {
   /** The GET constant. */
   GET,
   /** The POST constant. */
   POST,
   /** The OPTIONS constant. */
   OPTIONS,
   /** The HEAD constant. */
   HEAD,
   /** The PUT constant. */
   PUT,
   /** The DELETE constant. */
   DELETE,
   /** The TRACE constant. */
   TRACE,
   /** The CONNECT constant. */
   CONNECT,
   /** The PATCH constant. */
   PATCH;
}
</pre>

<h4>Constant Fields</h4>
<p>In addition to basic constants, there is support for fields in enums. This can be helpful, especially when implementing interfaces.</p>
<p>When implementing interfaces, stub methods will not be generated. This means that it is only worth implementing interfaces with existing enum methods (e.g. name) or no methods.</p>

<p>Enums can extend interfaces, existing or generated.</p>
<code>XML Source</code>
<pre>
&lt;Enum name="HttpStatusCode">
   &lt;Extends type="IHttpStatusCode" />
   &lt;Constant name="OK">
      &lt;Field name="code" type="int" value="200" />
   &lt;/Constant>
   &lt;Constant name="NOT_FOUND">
      &lt;Field name="code" type="int" value="404" />
   &lt;/Constant>
   &lt;Constant name="INTERNAL_SERVER_ERROR">
      &lt;Field name="code" type="int" value="500" />
   &lt;/Constant>
&lt;/Enum>

&lt;Interface name="IHttpStatusCode">
   &lt;Method name="getName" returnType="int" />
&lt;/Interface></pre>

<code>Generated Code</code>
<pre>
public enum HttpStatusCode implements IHttpStatusCode {

   /** The OK constant. */
   OK(200),
   /** The NOT_FOUND constant. */
   NOT_FOUND(404),
   /** The INTERNAL_SERVER_ERROR constant. */
   INTERNAL_SERVER_ERROR(500);

   /** The code field. */
   private final int code;

   private HttpStatusCode(int code) {
      this.code = code;
   }

   /**
    * Getter for the code field.
    * @return the value of the code field.
    */
   public int getCode() {
      return code;
   }
}

public interface IHttpStatusCode {

   int getCode();
}
</pre>


<h3 id="interfaces" class="page-header link-offset">Interfaces</h3>

<h4>A Basic Interface</h4>
<p>Interfaces are automatically generated for beans and other types, however it will often be helpful to specify and generate interfaces
independently. Most definitions can implement an interface using the Extends element.</p>

<p>You can even use basic generics in definitions!</p>
<code>XML Source</code>
<pre>
&lt;Inteface name="ICache{K, V}">
   &lt;Method name="size" returnType="int" />
   &lt;Method name="isEmpty" returnType="boolean" />
   &lt;Method name="put" returnType="int">
      &lt;Parameter name="key" type="K" />
      &lt;Parameter name="value" type="V" />
   &lt;/Method>
   &lt;Method name="get" returnType="V">
      &lt;Parameter name="key" type="K" />
   &lt;/Method>
&lt;/Interface>
</pre>

<code>Generated Code</code>
<pre>
public interface ICache&lt;K, V> {
   int size();
   boolean isEmpty();
   boolean put(K key, V value);
   V get(K key);
}</pre>

<h4 id="generics">Generics</h4>
<p>In the example above I have introduced generics. They are supported in the API using the curly braces {} in place of the usual angle brackets &lt;&gt;
as these are prohibited in XML. Basic usage of generics has been tested for most types, however you may have issues with more complicated usage.</p>

<h3 id="aliases" class="page-header link-offset">Aliases</h3>
<p>An alias provides a simplified way of referencing classes in the definitions. Usually you would have to reference the fully qualified class name,
however an alias enables you to map it to a more friendly (shorter!) name.</p>

<p>We can avoiding the need for fully qualified names in definitions:</p>
<code>XML Source</code>
<pre>
&lt;Bean name="Time">
   &lt;Field name="unit" type="java.util.concurrent.TimeUnit" />
   &lt;Field name="value" type="long" />
&lt;/Bean></pre>

<p>By adding an alias, we can shorten all references to TimeUnit:</p>
<code>XML Source</code>
<pre>
&lt;Alias name="TimeUnit" type="java.util.concurrent.TimeUnit" />

&lt;Bean name="Time">
   &lt;Field name="unit" type="TimeUnit" />
   &lt;Field name="value" type="long" />
&lt;/Bean></pre>


<h4 id="naming">Naming Types</h4>
<p>Aliases highlight an important feature and restriction of the API. Each bean, enum, interface, alias, etc.. <b>must have a unique name</b>.
It can not be declared more than once, regardless of package or source file in which it is declared. This guarantees that any references to other
definitions or aliases can be made by the simple name, and package is never required.</p>
<p>This is a restriction that may cause some inconvenience as the number of definitions grows. However the clarity provided by every name being
unique is well worth it.</p>


<h3 id="validators" class="page-header link-offset">Validators</h3>
<p>A validator names and assigns restrictions to a data type. The validator can be referenced by name in any field definition (e.g. fields in a bean).
By referencing the validator, checks are automatically generated in the methods associated with that field.</p>
<p>The following validations are currently available:</p>
<ul>
<li>not null on any object (defaults to true if not specified - null is evil!)</li>
<li>size of collection, list, set, map</li>
<li>size of string</li>
<li>pattern of string</li>
<li>range of Byte, Short, Integer, Long, Float, Double</li>
<li>range of byte, short, int, long, float, double</li>
</ul>

<p>Some basic validator examples:</p>
<code>XML Source</code>
<pre>
&lt;Validator name="id" type="int" min="1" />
&lt;Validator name="name" type="String" min="6" max="255/>
&lt;Validator name="description" type="String" pattern="[a-zA-Z]+" />
&lt;Validator name="age" type="short" min="0" max="120" />
</pre>


<h3 id="comparators" class="page-header link-offset">Comparators</h3>
<h4>Comparing Classes</h4>
<p>As the compare method on beans is automatically generated, it is often desirable to select an alternative way to compare two beans.
It can also be applied to any two classes with getter methods.</p>
<p>Every comparator contains two flags to manipulate the ordering. The reverse flag reverses the order in which the fields are compared.
The swap flag swaps the natural ordering for each field.</p>

<code>XML Source</code>
<pre>
&lt;Comparator name="PersonComparator" type="Person">
   &lt;Field name="dateOfBirth" />
   &lt;Field name="name" />
&lt;/Comparator></pre>

<code>Generated Code</code>
<pre>
@Override
public int compare(Person compare1, Person compare2) {
   CompareToBuilder builder = new CompareToBuilder();
   if (reverse) {
      if (swap) {
         builder.append(compare2.getName(), compare1.getName();)
         builder.append(compare2.getDateOfBirth(), compare1.getDateOfBirth();)
      } else {
         builder.append(compare1.getName(), compare2.getName();)
         builder.append(compare1.getDateOfBirth(), compare2.getDateOfBirth();)
      }
   } else {
      if (swap) {
         builder.append(compare2.getDateOfBirth(), compare1.getDateOfBirth();)
         builder.append(compare2.getName(), compare1.getName();)
      } else {
         builder.append(compare1.getDateOfBirth(), compare2.getDateOfBirth();)
         builder.append(compare1.getName(), compare2.getName();)
      }
   }
   return builder.toComparison();
}
</pre>


<h3 id="adaptors" class="page-header link-offset">Adaptors</h3>
<h4>Adapting Classes</h4>
<p>Occasionally it is necessary to create one class from the state of another. An adaptor can set the appropriate fields from one class to another.</p>

<code>XML Source</code>
<pre>
&lt;Adaptor name="PersonAdaptor" from="Person" to="FacebookUser">
   &lt;Field from="name" />
   &lt;Field from="email" />
&lt;/Adaptor></pre>

<code>Generated Code</code>
<pre>
@Override
public FacebookUser adapt(Person from) {
   FacebookUser to = new FacebookUser();
   to.setName(from.getName());
   to.setEmail(from.getEmail());
   return to; 
}
</pre>


<h3 id="executablebeans" class="page-header link-offset">Executable Beans</h3>

<h4>An Executable Bean</h4>
<p>Most services will have a requirement to handle requests for data, or make requests to other services for data. The executable bean provides a layer to facilitate this process.
An executable bean effectively represents a <i>method call</i>.</p>
<ul>
<li>The bean fields represent the parameters to the method call, and are typically basic types.</li>
<li>The bean implements the IExecutableBean&lt;R> interface, with R representing the return type of the method call.
This type can be any object, ideally another bean.</li>
</ul>

<code>XML Source</code>
<pre>
// We add the returnType attribute
// which denotes the return type of the executable method call

&lt;Bean name="LoginUser" returnType="String">
   &lt;Field name="email" validator="email" />
   &lt;Field name="password" validator="password" />
&lt;/Bean></pre>

<p>The resulting bean is just like any other, however it implements <code>IExecutableBean</code> which extends <code>IBean</code>.</p>
<code>Generated Code</code>
<pre>
public class LoginUser implements ILoginUser {

   /** The email field. */
   private String email = null;
   /** The password field. */
   private String password = null;
}

public interface ILoginUser extends IExecutableBean&lt;Long>, Comparable&lt;ILoginUser> {

   int SERIALIZATION_ID = 1101;

...
</pre>

<h4>Serialization</h4>
<p>When sending and receiving requests for data, whether by HTTP or binary, the request needs to be serialized. This serialization can be a text format
such as JSON or XML for low volume communication, but often needs to be in a binary format for optimal performance.</p>

<p>Currently, three serialization formats are supported:</p>
<code>XML Source</code>
<pre>
&lt;JsonSerializer type="LoginUser" />
&lt;XmlSerializer type="LoginUser" />
&lt;DataSerializer type="LoginUser" /></pre>

<p>The resulting serialization code includes read and write methods.</p>

<code>Generated Code</code>
<pre>
public class LoginUserDataSerializer extends ObjectSerializer&lt;ILoginUser> {

   @Override
   public ILoginUser readValue(IDataReader reader) throws IOException {
      String param1 = reader.readObject(new StringSerializer(false));
      String param2 = reader.readObject(new StringSerializer(false));
      return new LoginUser(param1, param2);
   }

   @Override
   public void writeValue(IDataWriter writer, ILoginUser object) throws IOException {
      writer.writeObject(object.getEmail(), new StringSerializer(false));
      writer.writeObject(object.getPassword(), new StringSerializer(false));
   }
}</pre>

<h4>Data Serialization</h4>
<p>As both XML and JSON formats are self explanatory, I will just include a brief explanation of the binary 'data' format. This format is
significantly more efficient than the text formats. It is faster to serialize and deserialize. The size of requests and responses is also
much smaller.</p>
<p>It is worth noting it is not the in-built Java serialization. It is more efficient, but achieves this by making assumptions that Java
serialization does not. It is well tested and stable, but like all serialization it is vulnerable to versioning changes.</p>


<h3 id="datastores" class="page-header link-offset">Data Stores</h3>

<h4>SQL Backed Data Stores</h4>
<p>One of the most powerful features of this API, the data store, provides a simple interface to a database table.
The following implementations are automatically generated from a datastore definition.</p>
<ul>
<li><a target="_blank" href="http://www.h2database.com/">H2</a></li>
<li><a target="_blank" href="http://hsqldb.org/">HyperSQL</a></li>
<li><a target="_blank" href="https://db.apache.org/derby/">Apache Derby</a></li>
</ul>

<h4>Complimentary Data Stores</h4>
<p>In addition to the SQL implementations, a selection of other utility data store implementations are generated.</p>
<table class="table">
<tr><td>Map</td><td>A <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/Map.html">Map</a> backed DataStore implementation, useful for caching or as an in-memory table.</td></tr>
<tr><td>Delegate</td><td>A simple delegate DataStore</td></tr>
<tr><td>Concurrent</td><td>A delegate DataStore that uses a <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/ReadWriteLock.html">ReadWriteLock</a> on individual method calls.</td></tr>
<tr><td>Copy</td><td>A delegate DataStore that can be configured to clone values stored or retrieved.</td></tr>
<tr><td>Write Behind</td><td>A delegate DataStore that uses an <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html">ExecutorService</a> to execute write methods asynchronously.</td></tr>
<tr><td>Cached Persister</td><td>A DataStore that delegates read methods to one DataStore (typically a cache), and write methods to another
DataStore (typically a persister).</td></tr>
</table>


<h4>A Basic Data Store</h4>
<p>The definition of a data store first requires the definition of at least two beans.
<ul>
<li>A Row Bean - the fields represent the full set of columns in the table</li>
<li>A Key Bean - the fields are a subset of the row</li>
</ul>
<p>It is important to specify a constructor in the key bean over the row bean. It is also desirable to make the key bean immutable, although not mandatory.</p>
<p>A data store is defined by its row and key beans</p>

<code>XML Source</code>
<pre>
&lt;Bean name="UserRow">
   &lt;Field name="id" type="int" />
   &lt;Field name="email" type="String" />
   &lt;Field name="password" type="String" />
&lt;/Bean>

&lt;Bean name="UserKey">
   &lt;Constructor type="IUserRow" />
   &lt;Field name="id" type="int" />
&lt;/Bean>

&lt;DataStore name="UserTable" element="UserRow" key="UserKey" /></pre>

<p>By default all the different data store variants are generated... To selectively disable generation, the following attributes are available.</p>
<ul>
<li><code>sql="false"</code></li>
<li><code>map="false"</code></li>
<li><code>copy="false"</code></li>
<li><code>delegate="false"</code></li>
<li><code>concurrent="false"</code></li>
<li><code>writeBehind="false"</code></li>
<li><code>cachedPersister="false"</code></li>
</ul>
<p>It is not currently possible to selectively disable generation of individual SQL implementations.</p>

<h4>IDataView & IDataStore</h4>
<p>There are two interfaces that form the bases of all the data store implementations <code>IDataView</code> and <code>IDataStore</code>. The view is
a read only version of the store, which extends it.</p>

<p>The view is read only</p>
<pre>
public interface IDataView&lt;R> {
   Lock getReadLock();
   boolean exists();
   int size();
   boolean isEmpty();
   boolean contains(R row);
   List&lt;R> getAll();
}</pre>

<p>The store extends the view and is both read and write</p>
<pre>
public interface IDataStore&lt;R> extends IDataView&lt;R> {
   Lock getWriteLock();
   void create();
   void destroy();
   void clear();
   void remove(R row);
   void add(R row);
   void set(R row);
   void addAll(Collection&lt; extends R> elements);
   void setAll(Collection&lt; extends R> elements);
   void removeAll(Collection&lt; extends R> elements);
}</pre>

<p>Notice that the data store looks very similar to a collection. The interfaces both expose access to a read and write lock,
used for locking in concurrent versions of the data store.</p>

<h4>Map Data Store</h4>
<p>It is not always necessary to store data in the database directly. The map data store provides an alternative which can be used
to store data in memory.</p>
<p>The map store delegates to an implementation of the Map interface.</p>

<code>Generated Code</code>
<pre>
public class MapUserTable implements IUserTable {

   private final Map&lt;IUserId, IUser> map;
   private final ReadWriteLock reentrantLock;
   private final AtomicInteger autoIncrement;
   private final Set&lt;String> emailSet = new HashSet&lt;String>();

   public MapUserTable(Map&lt;IUserId, IUser> map) {
      if (map == null) {
         throw new NullPointerException("map");
      }
      this.map = map;
      this.reentrantLock = new ReentrantReadWriteLock(true);
      this.autoIncrement = new AtomicInteger(0);
   }

   @Override
   public void add(IUser element) {
      if (emailSet.contains(element.getEmail())) {
         throw new IllegalStateException("email already exists: " + element.getEmail());
      }
      UserId key = getKey(element);
      if (map.containsKey(key)) {
         throw new IllegalStateException("key already exists: " + key);
      }
      if (autoIncrement.get() < element.getId()) {
         autoIncrement.set(element.getId());
      }
      map.put(key, element);
   }

   @Override
   public IUser get(IUserId key) {
      if (key == null) {
         throw new NullPointerException("key");
      }
      return map.get(key);
   }

}</pre>

<h4>Concurrent Data Store</h4>
<p>The concurrent data store provides a thread safe implementation of the data store. It wraps a delegate data store,
using a read lock on all view methods and a write lock on any mutative methods.</p>
<p>The concurrent data store users locking on all methods</p>

<code>Generated Code</code>
<pre>
public class ConcurrentUserTable implements IUserTable {

   private final IUserTable delegate;

   public ConcurrentUserTable(IUserTable delegate) {
      if (delegate == null) {
         throw new NullPointerException("delegate");
      }
      this.delegate = delegate;
   }

   @Override
   public IUser get(IUserId key) {
      Lock lock = getReadLock();
      lock.lock();
      try {
         return delegate.get(key);
      } finally {
         lock.unlock();
      }
   }

   @Override
   public void add(IUser element) {
      Lock lock = getWriteLock();
      lock.lock();
      try {
         delegate.add(element);
      } finally {
         lock.unlock();
      }
   }
}
</pre>


<h4>Write Behind Data Store</h4>
<p>The concurrent data store provides a thread safe implementation of the data store. It wraps a delegate data store,
a read lock on all view methods and a write lock on any mutative methods.</p>
<p>The concurrent data store uses locking on all methods</p>

<code>Generated Code</code>
<pre>
public class WriteBehindUserTable implements IUserTable {

   private final IUserTable delegate;
   private final ExecutorService executor;

   public WriteBehindUserTable(IUserTable delegate, ExecutorService executor) {
      this.delegate = delegate;
      this.executor = executor;
   }

   @Override
   public IUser get(final IUserId key) {
      // Synchronous
      Future<IUser> future = executor.submit(new Callable<IUser>() {
         public IUser call() {
            return delegate.get(key);
         }
      });

      try {
         return future.get();
      } catch(Exception e) {
         throw Throwables.propagate(e);
      }
   }

   @Override
   public void add(final IUser element) {
      // Asynchronous (Write Behind)
      executor.submit(new Runnable() {
         public void run() {
            delegate.add(element);
         }
      });
   }
}</pre>


<h4>Copy Data Store</h4>
<p>The copy data store provides a way of protecting a data store from external interference. Any data store that maintains references to the
object added to or retrieved from itself after method call complete, such as a cache, is open to unintentional abuse. Unless the objects are
immutable, any manipulation of the object will change its state in the data store.</p>

<code>Generated Code</code>
<pre>
public class CopyUserTable implements IUserTable {

   private final boolean copyOnRead;
   private final boolean copyOnWrite;
   private final IUserTable delegate;

   public CopyUserTable() {
      if (delegate == null) {
         throw new NullPointerException("delegate");
      }
      this.delegate = delegate;
      this.copyOnRead = copyOnRead;
      this.copyOnWrite = copyOnWrite;
   }

   @Override
   public void add(IUser element) {
      if (copyOnWrite) {
         element = new User(element);
      }
      delegate.add(element);
   }

   @Override
   public IUser get(IUserId key) {
      IUser returnValue = delegate.get(key);
      if (copyOnRead) {
         returnValue = new User(returnValue);
      }
      return returnValue;
   }
}
</pre>


<h4>Cached Persister Data Store</h4>
<p>The cached persister data store provides an efficient means of accessing a data store that is small enough to be cached in memory. It
references two data stores, one as a cache, the other as a persister. Read methods access the cache only, while write methods write to both the
cache and the persister. The underlying SQL table is kept up to date, while read access to the table is exceptionally fast using the cache.</p>
<p>The cached persister data store is backed by both a cache and an underlying SQL persister.</p>

<code>Generated Code</code>
<pre>
public class CachedPersisterUserTable implements IUserTable {

   private final IUserTable cache;
   private final IUserTable persister;

   public CachedPersisterUserTable(IUserTable cache, IUserTable persister) {
      this.cache = cache;
      this.persister = persister;
   }

   @Override
   public void add(IUser element) {
      cache.add(element);
      persister.add(element);
   }

   @Override
   public IUser get(IUserId key) {
      return cache.get(key);
   }
}
</pre>

<p>Typically this data store is combined with the write behind data store to provide exceptional read and write access speeds.
Reads are made directly in to the cache, and writes are written asynchonously. For thread safety the entire thing can be wrapped
in a concurrent data store!</p>
<p>To protect the data store against the mutation of added or accessed rows, a copy data store can also be used. This clonse the
rows read from and written to the data store, so developer manipulation of the objects outside the store has no effect on its internal state.</p>


</div>

<div class="footer">
	<div class="container">
		<p class="text-muted">© 2015 javabi.com</p>
	</div>
</div>


</body>