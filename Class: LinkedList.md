# Class: LinkedList<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*List*](../wiki/Interface:%20List)<T\>

## Constructors

### constructor

\+ **new LinkedList**<T\>(): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Defined in: [structures/list/linkedList.ts:10](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L10)

## Properties

### length

• `Protected` **length**: *number*

Defined in: [structures/list/linkedList.ts:9](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L9)

___

### tail

• `Protected` `Optional` **tail**: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Defined in: [structures/list/linkedList.ts:10](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L10)

## Accessors

### size

• get **size**(): *number*

The number of elements in this list

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List).[size](../wiki/Interface:%20List#size)

Defined in: [structures/list/linkedList.ts:89](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L89)

## Methods

### \_get

▸ `Protected`**_get**(`index`: *number*): [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |

**Returns:** [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Defined in: [structures/list/linkedList.ts:121](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L121)

___

### add

▸ **add**(`index`: *number*, `value`: T): *boolean*

Add the element at the specified index

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `value` | T |

**Returns:** *boolean*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:16](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L16)

___

### clear

▸ **clear**(): *void*

Removes all elements

**Returns:** *void*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:29](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L29)

___

### get

▸ **get**(`index`: *number*): *undefined* \| T

Return the element at the specified index

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:34](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L34)

___

### pop

▸ **pop**(): *undefined* \| T

Retrieves and removes the end of the list

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:47](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L47)

___

### push

▸ **push**(`value`: T): *boolean*

Inserts the specified value into the end of the list

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *boolean*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:41](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L41)

___

### remove

▸ **remove**(`index`: *number*): *undefined* \| T

Retrieves and removes the element at the given index

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:51](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L51)

___

### set

▸ **set**(`index`: *number*, `element`: T): *undefined* \| T

Update the element at the specified index

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `element` | T |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:65](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L65)

___

### shift

▸ **shift**(): *undefined* \| T

Retrieves and removes the first element in the list

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:75](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L75)

___

### toArray

▸ **toArray**(): T[]

Converts the list into an array

**Returns:** T[]

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:93](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L93)

___

### unshift

▸ **unshift**(`value`: T): *boolean*

Inserts the specified value into the front of the list

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *boolean*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [structures/list/linkedList.ts:106](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/list/linkedList.ts#L106)
