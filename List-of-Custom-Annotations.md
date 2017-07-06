There are several optional annotations that can be put on ColdFusion Components, their functions and their arguments to help DocBox determine certain things that ColdFusion doesn’t natively describe.

These are here to help aid in automating the documentation of your object model.

## `return`

You can annotate a function with a `return` to further describe the return type and metadata. This can be used alongside the normal `returnType` of a function.

```js
/**
* Returns funky metadata objects
* 
* @return Instance of `hello.test.ObjectMetadata`
*/
function getMetadata(){

}
```

## `doc_abstract`

This is an annotation that is placed on a ColdFusion Component declaration that tells DocBox that this CFC is deemed to be `abstract`, and therefore should be documented as such.

You can set this in the following ways, either inline in the component declaration or in hints.

```cfs
/**
 * @doc_abstract true
 */
component doc_abstract="true" { ... }
```

### Annotation Effects

The following effects in documentation will occur when `doc_abstract="true"` on a CFC.

<table id="pkam" border="1" bordercolor="#000000" cellpadding="3" cellspacing="0" width="100%">
<tbody>
<tr>
  <td width="50%">
    <b>Documentation Strategy<br /></b>
  </td>      
  <td width="50%">
    <b>Effect<br /></b>
  </td>
</tr>

<tr>
  <td width="50%">
    HTML API<br />
  </td>
  <td width="50%">
    Class declaration will read:<br />
  <em>public abstract class Foo</em>
  </td>
</tr>

<tr>
  <td width="50%">
    Eclipse UML2 Tools<br />
  </td>

  <td width="50%">
    Class is declared <em>abstract</em> within the UML diagram
  </td>
</tr>
</tbody>
</table>

## `doc_generic`

This is an annotation that can be placed on either a function or argument declaration.  This annotation is used to specify what generic type is being used, which is particularly useful when a return or argument type is an `array` or a `struct` or `any`.

For example, if I have:

```js
private array function getFooArray(){
  return instance.foo;
}

private void setFooArray( required array foo ){
  instance.foo = arguments.foo;
}
```

Then there is no way to determine what the type of object or value that is stored in that array, or if that is even important. It is useful to be able to specify this in generated documentation, as then future developers will know what objects are expected within that array/struct.

Therefore the `doc_generic` annotation can be used on the return type to show that we are using an array of `com.Foo` objects in this array.  We can write it in different formats, either inline or in hints.

```js
/**
 * Get foo array
 * 
 * @doc_generic com.Foo
 */
private array function getFooArray(){
  return instance.foo;
}

// Inline
private array function getFooArray() doc_generic="com.Foo"{
  return instance.foo;
}
```

This tells DocBox that the return type is an array of objects of type `com.Foo`, and it can generate documentation based on this.

You can also list generic types, which is particularly useful for collections with key-value pairs. For example, if a `struct` argument uses a UUID as a key, and a `string` as the value, you could declare that as follows:

```js
/**
 * Set my struct
 * @myStruct.doc_generic uuid,string
 */
private void function setMyStruct( required struct myStruct ){
  instance.myStruct = arguments.myStruct;
}

// Inline
private void function setMyStruct( 
  required struct myStruct doc_generic="uuid,string" 
){
  instance.myStruct = arguments.myStruct;
}
```

> **Note:** It should be noted that the `generic` annotation can be applied to **any** function return type or argument declaration, so you can use it as you deem necessary.  

### Annotation Effects

The following effects in documentation will occur when `docbox_generic="Foo"` on a CFC's function or argument declaration  


<table id="pkam" border="1" bordercolor="#000000" cellpadding="3" cellspacing="0" width="100%">
<tbody>
<tr>
  <td width="50%">
  <b>Documentation Strategy<br /></b>
  </td>

  <td width="50%">
  <b>Effect<br /></b>
  </td>
</tr>

<tr>
  <td width="50%">
  HTML API<br />
  </td>

  <td width="50%">
  Return or argument type declarations will be documented as: <em>array&lt;Foo&gt;</em><br />And <em>Foo</em> will be linked to the class's documentation page.
  </td>
</tr>

<tr>
  <td width="50%">
  Eclipse UML2 Tools<br />
  </td>

  <td width="50%">
  If the generic type is a CFC type, an association will be defined in the UML between the CFC and the generic type.<br />
  </td>
</tr>  
</tbody>
</table>