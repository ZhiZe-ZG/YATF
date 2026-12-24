# YATF Design Draft

**English** · [简体中文](zh-Hans.md)

This is the primary draft. If a translation differs, the English text takes precedence.

Yet Another Tabular Format · A YAML-based data description language

24 December 2026 · For discussion and prototyping

- **Files and types** · [01 Goals and scope](#01-goals-and-scope) · [02 From a data instance to its type library](#02-from-a-data-instance-to-its-type-library) · [03 Type libraries and built-in values](#03-type-libraries-and-built-in-values) · [04 Five type constructors](#04-five-type-constructors)
- **Organization and recursion** · [05 Table constraints and references](#05-table-constraints-and-references) · [06 A type for an entire binary tree](#06-a-type-for-an-entire-binary-tree) · [07 Recursive definitions and finite values](#07-recursive-definitions-and-finite-values) · [08 Validating recursive declarations](#08-validating-recursive-declarations) · [09 Storing nodes and occurrences by ID](#09-storing-nodes-and-occurrences-by-id)
- **Validation and decisions** · [10 From files to acceptance cases](#10-from-files-to-acceptance-cases) · [11 Trade-offs and open questions](#11-trade-offs-and-open-questions)

## 01 Goals and scope

YATF uses finite YAML documents to describe objects, relationships between objects, and constraints on them. The prototype starts with the rows and columns of a CSV file. A YAML mapping represents one row, and an ordered sequence holds the table. The longer-term goal is to give objects, propositions, and expressions in natural language a formal representation that authors can refine over time.

**Core design.** Keep the rules for constructing values, the organization of data, and the instances themselves separate. All three are data that tools can parse directly. External tools handle validation and queries. The language defines no user functions, evaluation order, or term rewriting rules.

### Types, constraints, and data

Each product has an ID, a name, and a stock count. A tool can check that the stock count is an integer by inspecting a single field. To check that the ID is unique in this table, it must compare rows. Putting both rules in the product type would make it harder to reuse the same record type in tables with different requirements.

| Layer | Question | Product example |
| --- | --- | --- |
| Type library | How is a value constructed? | A product has six fields. Its name comes from a finite enumeration. |
| Schema | What type describes the entire data object, and what other conditions apply? | The object is a list of products with unique IDs. |
| Data instance | What does this snapshot record? | Product 001 is a towel with 12 units in stock. |

### How to read this draft

**Current conventions.** Sections 02–05 describe the separate and combined file layouts and the semantics of the four constraints. A case “passes” when it satisfies the rules under consideration.

**Candidate designs.** Sections 06–09 use the expression x + x to explore binary trees, inductive types, and nodes referenced by ID. Section 10 lists acceptance cases. Section 11 discusses trade-offs and lists sources.

### Motivation

An early prototype used Nickel to describe tables with constraints. Saving only the evaluated result could lose the original definitions, references, and constraints. YATF stores declarations directly so that an editor can change a record and write back the original type reference. Natural language parsing, expression evaluation, automated reasoning, and transaction management remain outside the language.

## 02 From a data instance to its type library

Types, schemas, and data can live in separate files or in one document. In both layouts, `schema.type` describes the entire value of `data`. The other constraints are optional. When several are declared, satisfying the schema requires satisfying them all.

The examples use the same YAML in both language editions. In the inventory examples, `商品目录` is the product catalog, `编号` is an ID, `商品编号` is a product ID, and `数量` is a quantity. `东仓` and `西仓` are the east and west warehouses.

| Constraint | Purpose | Example |
| --- | --- | --- |
| `type` | Specify the type of the entire data object | `type: 库存列表` |
| `unique` | Check uniqueness of complete elements or individual fields | `unique: [商品编号]` |
| `order` | Check row order using the specified column priorities | `order: [商品编号]` |
| `references` | Check that each non-null local value occurs in the target column | `references: [[商品编号, 商品目录, 编号]]` |

### File headers and imports

A file that needs external definitions lists their paths once under `imports` at the start of the file. It can import both type definitions and named list or vector objects. A file with no imports may omit this entry.

```yaml
imports: [shared.types.yaml, catalog.yatf.yaml]
```

Write `imports` as the first top-level entry. Readers process imports before resolving names. The order of YAML mapping keys has no semantic significance [1]. The order of paths in `imports` gives no name precedence.

| Syntax | Target | Where to look |
| --- | --- | --- |
| `imports: [shared.types.yaml, catalog.yatf.yaml]` | Files | Relative to the directory of the file containing `imports` |
| `schema: products.schema.yaml` | The schema file for a data object | Relative to the directory of the file containing `schema` |
| `type: 库存列表` | A type definition | Built-in, local, and imported types |
| `references: [[商品编号, 商品目录, 编号]]` | Column `编号` of the object named `商品目录` | Local and imported named objects |

An inline `schema` uses the imports of its containing file. A separate schema file may also start with `imports`. Here, `products.yaml` only needs to identify its schema. The schema file `products.schema.yaml` imports the type library.

### Data instance in `products.yaml`

```yaml
schema: products.schema.yaml

data:
  - 编号: "001"
    名称: 毛巾
    库存: 12
    单重kg: 0.15
    上架: true
    备注: null

  - 编号: "002"
    名称: 浴巾
    库存: 0
    单重kg: 0.65
    上架: false
    备注: ""
```

### Schema in `products.schema.yaml`

```yaml
imports: [types.yaml]

type: 商品列表
unique: [编号]
```

### File references and type references

In the separate layout, the file referenced by `schema` contains the schema entries directly. The declaration `type: 商品列表` applies to all of `data`. The type library defines `商品列表` (product list) as `list: 商品`, so each row must be a `商品` (product). With `type: 商品`, the entire value of `data` would have to be one product record.

The `struct` for `商品` requires an `编号` field in every row. Its type `str` excludes `null`, and `unique: [编号]` rules out duplicate IDs. Together, these conditions allow each product to be located by its ID.

Type names resolve solely through declarations. The YAML parser reads `商品列表` as a string. An external validator finds the definition with that name in the imported library. Several snapshots may use the same schema. Uniqueness is checked independently within each `data` value.

### Combined layout in `inventory.yatf.yaml`

Type definitions and named data objects appear side by side at the top level. Top-level names must be unique within a file. A type and a data object in the same file cannot share a name.

The immediate properties of each named entry determine its category.

- A **type definition** uses exactly one constructor from `enum`, `union`, `struct`, `list`, and `vector`.
- A **named data object** contains both `schema` and `data`. Its `schema` may be an inline schema or a path to a schema file.

An entry that mixes a constructor with `schema` or `data`, or fits neither form, is a declaration error. Nested field names do not affect classification. For example, a `struct` can have a field called `data`.

This document contains four type definitions, a product catalog, and two warehouses.

```yaml
目录项:
  struct:
    编号: str
    名称: str
目录列表:
  list: 目录项
库存项:
  struct:
    商品编号: str
    数量: int
库存列表:
  list: 库存项

商品目录:
  schema:
    type: 目录列表
    unique: [编号]
  data:
    - {编号: "001", 名称: 毛巾}
    - {编号: "002", 名称: 浴巾}

东仓:
  schema:
    type: 库存列表
    unique: [商品编号]
    references:
      - [商品编号, 商品目录, 编号]
  data:
    - {商品编号: "001", 数量: 12}
    - {商品编号: "002", 数量: 5}

西仓:
  schema:
    type: 库存列表
    unique: [商品编号]
    references:
      - [商品编号, 商品目录, 编号]
  data:
    - {商品编号: "001", 数量: 8}
```

The warehouses share the `库存列表` (inventory list) type and reference the same `商品目录`. Each checks `商品编号` for uniqueness independently. ID `"001"` may appear once in each warehouse. Adding a second row with that ID to `东仓` violates only its `unique` constraint. Removing `"001"` from the catalog breaks `references` in both warehouses.

### Splitting the same inventory across three files

Move the shared types and the product catalog into separate files. Each warehouse keeps its original `schema` and `data`. The filenames below illustrate one possible layout.

**Shared type library** · `shared.types.yaml`

```yaml
目录项:
  struct:
    编号: str
    名称: str
目录列表:
  list: 目录项
库存项:
  struct:
    商品编号: str
    数量: int
库存列表:
  list: 库存项
```

**Product catalog** · `catalog.yatf.yaml`

```yaml
imports: [shared.types.yaml]

商品目录:
  schema:
    type: 目录列表
    unique: [编号]
  data:
    - {编号: "001", 名称: 毛巾}
    - {编号: "002", 名称: 浴巾}
```

**Warehouse data** · `stock.yatf.yaml`

```yaml
imports: [shared.types.yaml, catalog.yatf.yaml]

东仓:
  schema:
    type: 库存列表
    unique: [商品编号]
    references:
      - [商品编号, 商品目录, 编号]
  data:
    - {商品编号: "001", 数量: 12}
    - {商品编号: "002", 数量: 5}

西仓:
  schema:
    type: 库存列表
    unique: [商品编号]
    references:
      - [商品编号, 商品目录, 编号]
  data:
    - {商品编号: "001", 数量: 8}
```

The shared library supplies `库存列表`, and the catalog file supplies `商品目录`. A `references` entry always names an object. Moving the catalog file only requires updating the corresponding import path.

### Name resolution after imports

1. **Imported declarations.** Each file provides the types and explicitly named list and vector objects it defines. Each imported object retains its own `schema` and `data`. Imports never concatenate tables.
2. **Visibility.** A file sees its own declarations and names defined in files it imports directly. Each imported file resolves its own dependencies. Even when the warehouse file imports the catalog, it must directly import the library defining `库存列表`. An external `schema` can use both the names visible to the data file and those it imports directly.
3. **Name conflicts.** Look up types and objects separately according to context. Count a declaration only once when several paths lead to the same file. If distinct declarations of the same category introduce the same name into scope, report the name and source files. Import order cannot resolve the conflict.
4. **Object identity.** A standalone pair of `schema` and `data` entries can describe an anonymous instance. To let another file refer to it by name, give it an explicit name such as `商品目录`. A filename never supplies an implicit object name.
5. **Mutual references.** During one load, collect each file’s declarations once, then resolve the references together. If files import one another, skip files already collected. Every cross-file reference still requires direct visibility. Section 08 discusses recursive types separately.

## 03 Type libraries and built-in values

A standalone type library contains only type definitions after its optional `imports` header. Each definition has the same form as in a combined file, so an entire entry can move unchanged between layouts. Collect names before resolving references to make type resolution independent of declaration order.

### Type library in `types.yaml`

```yaml
商品名:
  enum: [毛巾, 浴巾, 方巾]

可空文本:
  union: [str, "null"]

商品:
  struct:
    编号: str
    名称: 商品名
    库存: int
    单重kg: float
    上架: bool
    备注: 可空文本

商品列表:
  list: 商品

三维向量:
  vector:
    type: float
    length: 3

二行三列矩阵:
  vector:
    type: 三维向量
    length: 2
```

### Built-in names and values

| Type name | Values | YAML examples |
| --- | --- | --- |
| `str`, `bool` | Strings and booleans | `"001"`, `true` |
| `int`, `float` | Integers and floating-point numbers | `12`, `0.15` |
| `"null"` | The type whose only value is null | `null` |
| `seq`, `map` | General sequences and mappings | `[1, true]`, `{x: 1}` |

The draft uses the YAML 1.2 Core Schema for scalar resolution [1]. The types `seq` and `map` check only the node kind. The constructors `list` and `struct` also check the contents. In a type position, `"null"` is a string naming a type. In data, `null` is the null value. Quoting IDs preserves leading zeros.

## 04 Five type constructors

Write $v \in T$ when value $v$ belongs to type $T$. Each constructor defines a membership test. Validation preserves the distinctions between parsed scalar types. It never converts strings to numbers or treats booleans as integers.

| Constructor | Parameters | Membership test |
| --- | --- | --- |
| `enum` | Finitely many scalar values | Both scalar type and value match a listed member |
| `union` | Type names | At least one branch accepts the value. Branches may overlap. |
| `struct` | A mapping from field names to type names | The key set matches exactly and each field passes its type check |
| `list` | An element type | The value is a finite ordered sequence and every element passes |
| `vector` | An element type and a nonnegative integer length | Every element passes and the length matches exactly |

### Enumerations and unions

An `enum` lists permitted values. A `union` lists permitted types. An empty enumeration has no members. If two enumerations both contain the string `A`, their union accepts `A` without recording which branch supplied it. To retain branch identity, add an explicit tag field to a struct.

A type name identifies a set of permitted values. If two enumerations have exactly the same members, an instance alone cannot reveal which name the author used. Serialization must preserve declarations and references to retain that distinction.

### Structs and nulls

Field names identify components. Field order has no effect on membership. Missing and extra fields are errors. A product must have a `备注` (notes) field, whose value may be a string or null. The forms `备注:` and `备注: null` are equivalent. The form `备注: ""` denotes an empty string. The validator never fills in missing fields.

### Lists and fixed-length vectors

A `list` admits empty sequences and repeated elements. Occurrences at different positions remain distinct even when their values are equal. A `vector` belongs to a family of types indexed by a natural number. For element type $T$ and length $n$, its values form the Cartesian product of $n$ copies of $T$. At length zero, the only sequence is `[]`.

$$
\operatorname{Vector}(T,n) = T^n, \qquad \operatorname{List}(T) = \bigcup_{n \ge 0} T^n.
$$

**A valid value for a two-by-three matrix**

```yaml
- [1.0, 2.0, 3.0]
- [4.0, 5.0, 6.0]
```

The outer length is 2 and each inner length is 3. Checking each level fixes the shape. Lengths currently use nonnegative integer literals and require no arithmetic evaluation. Replacing the outer `vector` with a `list` permits any number of rows while keeping exactly three floats in each row.

## 05 Table constraints and references

To satisfy a `schema`, a value must satisfy all its declared constraints. A type definition determines the shape of a value. Additional constraints can narrow the set of values that pass validation. This section focuses on data objects whose outer type is a `list` or `vector`. A table is a sequence of records. Reading and writing preserve row order. Reordering rows can change the result of `order` while leaving `unique` and `references` unchanged.

### Uniqueness with `unique`

The `unique` constraint has two forms. The value `true` checks complete elements. A flat list of field names checks each field independently. After resolving `schema.type`, the outer constructor and element type determine which forms apply. Here, `list<struct>` and `vector<struct>` abbreviate lists and fixed-length vectors of structs.

| Overall type | `unique: true` | `unique: [甲, 乙]` |
| --- | --- | --- |
| `list<struct>` | Compare complete records | Each of `甲` and `乙` is independently unique |
| `vector<struct>` | Compare complete records | Each of `甲` and `乙` is independently unique |
| Other `list` or `vector` | Compare complete elements | Declaration error |
| All other types | Pass automatically | Declaration error |

**Whole elements.** Any two top-level elements at different positions in the same `data` must have different values. Empty and single-element sequences pass automatically. If the elements are sequences, compare each sequence as a whole. For example, the matrix rows `[1, 1]` and `[1, 2]` differ. The repeated value inside the first row has no bearing on this check. When the outer type is neither `list` nor `vector`, the whole-element check passes automatically. Other constraints still apply.

**Individual fields.** For a list or vector of structs, `unique: [甲, 乙]` requires every value in column `甲` to be distinct and every value in column `乙` to be distinct. A duplicate in either column violates the constraint. Each field must appear directly in the element’s `struct` definition. Check the declaration even for a sequence of length zero. A nested list of field names is a declaration error.

This stocktake reuses `库存列表` from Section 02. The two rows share a product ID but have different quantities, so their complete records differ.

```yaml
盘点记录:
  schema:
    type: 库存列表
    unique: true
  data:
    - {商品编号: "001", 数量: 12}
    - {商品编号: "001", 数量: 5}
```

Changing only the declaration gives the following results.

| Declaration | Result | Reason |
| --- | --- | --- |
| `unique: true` | Pass | The complete records differ |
| `unique: [数量]` | Pass | The quantities are 12 and 5 |
| `unique: [商品编号]` | Fail | The product ID repeats |
| `unique: [商品编号, 数量]` | Fail | The product ID column fails its own check |

### Composite uniqueness with a struct

To allow a single record per product per warehouse, group the warehouse and product ID in one `struct` field and require that field to be unique. The validator compares all fields of the struct together.

```yaml
库存标识:
  struct:
    仓库: str
    商品编号: str
库存记录:
  struct:
    标识: 库存标识
    数量: int
三条库存记录:
  vector:
    type: 库存记录
    length: 3

库存:
  schema:
    type: 三条库存记录
    unique: [标识]
  data:
    - {标识: {仓库: 东仓, 商品编号: "001"}, 数量: 12}
    - {标识: {仓库: 西仓, 商品编号: "001"}, 数量: 8}
    - {标识: {仓库: 东仓, 商品编号: "002"}, 数量: 5}
```

The east warehouse appears twice, and product `"001"` appears in two warehouses. All three identifiers (`标识`) differ, so the check passes. Changing the third row’s product ID to `"001"` would give it the same identifier as the first row. The rows would then fail `unique: [标识]` even though their quantities differ. The same rule applies if the outer type changes to `list: 库存记录`.

### Row order with `order`

The `order` constraint applies to `list<struct>` and `vector<struct>`. List columns in order of priority. A bare column name means ascending order, equivalent to `[column, asc]`. Use `[column, desc]` for descending order. Both forms can appear in the same list, with an independent direction for each column.

Each column must be a field declared directly in the element’s `struct`. An explicit direction requires a two-element YAML sequence `[column, direction]`. Only lowercase `asc` and `desc` are valid directions. Check the declaration even when `data` is empty.

Compare each pair of adjacent records, examining columns from left to right. At the first differing column, ascending order requires the earlier value to be smaller and descending order requires it to be larger. No later column affects that pair. If all specified columns tie, the pair is in order. The validator preserves the input order. For an inversion, report both adjacent positions and the column that decided the comparison.

**Two ascending columns**

```yaml
分仓库存项:
  struct:
    仓库: str
    商品编号: str
    数量: int
分仓库存列表:
  list: 分仓库存项

分仓库存:
  schema:
    type: 分仓库存列表
    order: [仓库, 商品编号]
  data:
    - {仓库: A, 商品编号: "001", 数量: 12}
    - {仓库: A, 商品编号: "002", 数量: 5}
    - {仓库: B, 商品编号: "001", 数量: 8}
```

Here A precedes B, and `"001"` precedes `"002"`. The first two rows share a warehouse (`仓库`), so the product ID breaks the tie. Between rows two and three, the warehouse already determines the order. The product ID can therefore drop from `"002"` to `"001"`. Under `order: [商品编号, 仓库]`, those two rows would be out of order.

**Mixed directions on the same data**

Check warehouses in ascending order, then quantities within each warehouse in descending order. When quantities tie, check product IDs in the default ascending order.

```yaml
order:
  - 仓库
  - [数量, desc]
  - 商品编号
```

Writing every direction explicitly gives an equivalent declaration.

```yaml
order:
  - [仓库, asc]
  - [数量, desc]
  - [商品编号, asc]
```

The quantities 12 and 5 in warehouse A are in descending order. The validator need not compare 8 in warehouse B with 5 in warehouse A. Keep the outer list even for one column. Use `order: [数量]` for ascending quantity and `order: [[数量, desc]]` for descending quantity.

**Combining order and uniqueness**

The two levels of `order: [仓库, 商品编号]` allow a warehouse to appear more than once. The declaration `unique: [仓库, 商品编号]` checks the two columns independently, and both contain duplicates here. The constraints may appear separately or together.

### Reference existence with `references`

The value of `references` is a list of triples of the form `[local column, target object, target column]`. Each triple must hold independently for the whole check to pass. Omitting the property and writing `references: []` both specify no reference constraints.

```yaml
references:
  - [商品编号, 商品目录, 编号]
```

Each non-null `商品编号` in the inventory must occur in the `编号` column of `商品目录`. ID `"003"` satisfies `str` but is absent from the catalog in Section 02, so the reference check fails.

**Scope of declarations**

- Each side must be a list or vector of structs. Either container may reference the other. Each column must be a direct field of its own row type.
- All three components are name strings. Resolve the target object among local and imported named objects as described in Section 02. For a target in another file, list its path in `imports`. Neither a type name nor a file path can stand in for the target object name.
- A reference may target the current object or an object declared later. Objects may reference one another. The target object and both fields must exist even when the local data is empty or all local reference values are `null`.

**Matching values**

Let $A$ and $B$ be the local and target record sequences, with local column $x$ and target column $y$. Once the data passes type checking, a reference expresses the following inclusion dependency.

$$
\{a.x \mid a \in A,\ a.x \ne \mathrm{null}\}
\subseteq
\{b.y \mid b \in B\}.
$$

Each non-null local value needs at least one match. The target column may contain duplicates, and several local rows may reference the same value. An empty target permits no non-null local reference values. The check preserves row counts, order, and duplicates.

The local field must be present. Skip this reference check for a row only when the field type permits `null` and the entire field value is `null`. Empty strings, zero, and `false` still require matches.

Matching uses strict value equality. Scalars must match in both type and value, so `"1"`, `1`, and `true` are pairwise distinct. Compare structs recursively by field name and corresponding value, regardless of field order. Compare sequences by length and value at each position. A struct with a null component still requires a match for the entire struct.

### Unique targets and composite references

In Section 02, `references` on the inventory establishes that a product exists. The catalog’s `unique: [编号]` ensures at most one row per ID. Together, they give exactly one match for each non-null reference. A reference alone can still test for presence in a column with duplicates. A conventional tabular foreign key requires a unique target row [2]. YATF lets authors state the two conditions separately.

When a warehouse and a product ID jointly identify an inventory record, reuse the `库存标识` type from this section. Give that type to both the `库存标识` field of an outbound shipment and the `标识` field of an inventory record. Declare this constraint on the outbound shipments.

```yaml
references:
  - [库存标识, 库存, 标识]
```

Suppose the east warehouse stocks `"002"` and the west warehouse stocks `"001"`. These facts alone say nothing about whether the west warehouse stocks `"002"`. Matching the entire struct requires both components to occur in one target row. Two independent references could find their matches in different rows.

### Migrating older declarations

The current draft removes `primary_key` and `foreign_keys`. Both are invalid schema properties. Preserve the conditions the data actually requires when migrating.

| Purpose of the old declaration | Current expression |
| --- | --- |
| Non-null, unique ID | Require the struct field, give it a type excluding `null`, and declare `unique: [编号]` |
| Composite primary key | Group the components into one struct field, exclude `null` from the field and all components, and apply `unique` to the whole field |
| Require a target to exist | Declare `references` on the local object |
| Require exactly one matching row | Declare `references` locally and `unique` on the corresponding target column |

If several fields can each identify a record, the draft gives none of them priority. Each reference names its target column explicitly.

## 06 A type for an entire binary tree

**Candidate A.** A predefined type describes the whole tree. For discussion, suppose a type named `字符串二叉树` (binary tree of strings) assigns a string to every node. This name has no built-in status. The expression x + x illustrates why a tree preserves the positions of repeated occurrences.

### Tree schema in `expression.schema.yaml`

```yaml
type: 字符串二叉树
```

### Tree instance in `expression.yaml`

```yaml
schema: expression.schema.yaml

data:
  value: "+"
  left:  {value: x, left: null, right: null}
  right: {value: x, left: null, right: null}
```

### Proposed membership rules

Write `null` for the empty tree. A nonempty tree has exactly three fields, `value`, `left`, and `right`. The payload `value` must be a string. Each child is itself a tree. A leaf has two empty subtrees. A node with only a left child differs from one with only a right child.

Both leaves hold x, one at `data.left` and the other at `data.right`. Even if a future payload type permits nulls, a node with `value: null` would still occupy a position. An empty tree contains no node.

The type `字符串二叉树` constrains only shape and payload. Requiring a plus sign to have two operands and variables to occur only at leaves takes additional syntax rules. A binary tree imposes no ordering on node values.

This extension confines recursion to the membership check for a predefined type. The validator descends the tree while user-defined type libraries can remain acyclic.

## 07 Recursive definitions and finite values

**Candidate B.** Authors could define recursive structures in a type library. The same tree type could then occur in a product field, as a list element, or inside other objects. To assess the need for recursion, first consider what acyclic definitions can express.

### Unrolling one level

These definitions use existing constructors. Measure tree height by the number of edges from the root to the most distant leaf. A single leaf has height 0. The type `树1` allows height at most 1, enough for `x + x` in Section 06.

```yaml
叶:    {struct: {value: str, left: "null", right: "null"}}
子树0: {union: ["null", 叶]}
节点1: {struct: {value: str, left: 子树0, right: 子树0}}
树1:   {union: ["null", 节点1]}
```

In `(x + x) + x`, one child has children of its own, so the definition needs another level. A list can grow arbitrarily long, but adding elements at one level cannot impose the same recursive rule on every subtree.

### One declaration for any finite depth

```yaml
树:
  union: ["null", 节点]

节点:
  struct:
    value: str
    left: 树
    right: 树
```

Under this proposal, a schema can specify `type: 树`. The definitions of `树` (tree) and `节点` (node) refer to each other using existing constructors. The language would need to define the meaning of those recursive references. An inductive interpretation admits the empty tree and allows a new node to be built from two previously constructed subtrees. It accepts exactly the values obtainable by finitely many applications of those rules [3].

**Depth and size.** There is no single upper bound on the depth of all permitted trees. Each stored tree still contains finitely many nodes. Reading or validating a node with payload `"+"` never requires performing addition.

### Constraining the role of each node

If the only expressions are variables and binary addition, give the two kinds of nodes separate rules. This experiment with candidate B reuses the instance shape from Section 06.

```yaml
变量名: {enum: [x, y]}
加号: {enum: ["+"]}
变量项: {struct: {value: 变量名, left: "null", right: "null"}}
加法项: {struct: {value: 加号, left: 表达式, right: 表达式}}
表达式: {union: [变量项, 加法项]}
```

Replacing the root’s right child in Section 06 with `null` leaves a valid binary tree but fails the `表达式` (expression) check. A plus sign requires an expression on each side. When field rules distinguish the branches, an ordinary union can represent some tagged algebraic data types.

## 08 Validating recursive declarations

Cycles in declarations, cycles in data, and nontermination of validation are three separate issues. In a library that permits mutual recursion, declarations can lead back to the same type while validation progresses to smaller subvalues.

### Three forms of self-reference

| Illustrative definition | Meaning for finite values | Validation concern |
| --- | --- | --- |
| `Tree = EmptyTree ∪ Node` | A node contains two subtrees. The empty tree ends construction. | Each recursive step enters a subvalue |
| `Loop = {next: Loop}` | Every node requires another node, so no finite instance exists | Validation can descend, but construction has no base case |
| `Alias = Alias ∪ str` | The least solution is the set of strings | Trying the first branch can revisit the same value indefinitely |

### Interpreting recursive definitions

Let $T$ be the payload type, $X$ a recursive occurrence, and $1$ a type with one value. The plus signs below denote tagged disjoint unions. For binary trees, the YAML shapes `null` and mapping already distinguish an empty tree from a node.

$$
\begin{aligned}
\mathbb N &\cong \mu X.\,(1+X) \\
\operatorname{List}(T) &\cong \mu X.\,(1+T\times X) \\
\operatorname{Tree}(T) &\cong \mu X.\,(1+T\times X\times X)
\end{aligned}
$$

The symbol $\mu$ denotes a least fixed point. For trees, stage 0 contains only the empty tree. Each subsequent stage includes the empty tree and all nodes whose left and right subtrees both belong to the preceding stage. The union of all finite stages contains exactly the finite trees.

Natural numbers can be described by zero and successor. Finite lists can be empty or consist of a head and a remaining list. Recursion gives these structures a common description. Storage can still use integer literals and YAML sequences, so writing the number $n$ needs no chain of $n$ successor nodes.

### Recommendations for the prototype

**Check type dependencies first.** A minimal version could require acyclic dependencies between user-defined types. If recursion is introduced, check that every cycle includes a step into a proper subvalue, such as reading a struct field or a sequence element. Initially reject cycles that follow only names or union branches. RFC 8927 also discusses validation risks from cyclic references [4].

**Check whether finite values exist.** Descending into smaller values does not guarantee that a finite instance exists. The empty list gives a recursive list a base case. A positive-length vector whose elements must all have the vector’s own type has no such base case. A validator could diagnose recursive declarations with no finite instances while preserving the semantics of an explicitly empty enumeration.

**Check the instance last.** For finite inline values, descend through fields or elements. YAML representation graphs allow sharing and cycles through aliases [1]. For tree instances, consider rejecting aliases to an ancestor on the current path. A separate decision is needed on expanding acyclic sharing at each occurrence. Limits on depth and node count protect implementation resources. Report any exceeded limit explicitly.

## 09 Storing nodes and occurrences by ID

**Candidate C.** Store each node in a row and refer to its left and right children by ID. Type definitions can remain acyclic. Each node has an independent address, and the validator must check whether the entire table forms a tree.

### Defining node rows with existing constructors

```yaml
子节点编号:
  union: [str, "null"]

节点行:
  struct:
    id: str
    value: str
    left: 子节点编号
    right: 子节点编号

节点列表:
  list: 节点行
```

### Three records for the same expression tree

This example uses the types above. Both references target the current named object, `表达式节点` (expression nodes). Type, uniqueness, and reference existence checks apply directly. The additional conditions for a tree follow below.

```yaml
表达式节点:
  schema:
    type: 节点列表
    unique: [id]
    references:
      - [left, 表达式节点, id]
      - [right, 表达式节点, id]
  data:
    - {id: n0, value: "+", left: n1, right: n2}
    - {id: n1, value: x, left: null, right: null}
    - {id: n2, value: x, left: null, right: null}
```

Each `id` is a unique string, and `str` excludes `null`. The `left` and `right` fields of both leaves contain permitted nulls, so each corresponding reference check is skipped. Changing the root’s `right` to the missing ID `n3` would fail the right-child check. The two occurrences of x have separate node IDs. To represent the variable itself, both nodes could also reference a common symbol object.

### Node identity and symbol identity

```mermaid
flowchart TD
  A["n0 Addition"] -->|Left child| B["n1 Left occurrence"]
  A -->|Right child| C["n2 Right occurrence"]
  B -.->|Denotes| X["Symbol x"]
  C -.->|Denotes| X
```

Solid edges form the tree. Dashed edges show optional symbol references and do not count as parent-child relationships. Paths distinguish occurrences, but inserting or moving a subtree can change a path. Independent node IDs can track the same occurrence across versions.

### Checks beyond uniqueness and reference existence

| Counterexample | What reference existence establishes | Additional tree check |
| --- | --- | --- |
| Both child slots point to n1 | Both targets exist | Count incoming edges per slot. The two slots use n1 twice. |
| A node points to itself | Its own ID exists | Detect cycles along a path |
| Two nodes outside an otherwise valid tree point to each other | There may still be just one root with no incoming edges | Traversal from the root must reach every node |

Under this proposal, zero rows represent the empty tree. A nonempty tree has exactly one root with no incoming edges. Every other node has one incoming edge, and every node is reachable from the root. Sharing a subtree among several parents would require separate graph semantics.

## 10 From files to acceptance cases

The following sequence is a suggested workflow for an external validator. It reads declarations and instances without evaluating expressions in the data. Diagnostics should distinguish unresolved references, type mismatches, and table constraint violations.

### Loading and diagnostics

1. Start at the entry file. Follow `imports` and external `schema` paths, collect dependency files and declarations, and record each declaration’s origin. Establish direct visibility for each file before resolving type and object references. Reject missing files, duplicate mapping keys, undefined names, and ambiguous declarations.
2. Check where each constraint applies and validate its parameters. The field form of `unique` takes a flat list of names. Each `order` item is a column name or `[column, direction]`, and `references` takes a list of triples. Resolve each target object and check both fields. Complete these declaration checks even when `data` is empty.
3. Check the entire data value of each object against `schema.type`, then check its `unique` and `order` constraints.
4. Collect the values present in the target columns of local and imported objects, then check each `references` entry. Evaluate self-references, mutual references, and forward references against the data loaded in this run. No recursive expansion of target records is necessary.

A diagnostic should include the source file, data path, expected value, and actual value. For duplicate IDs, give both `data[1].编号` and the first occurrence at `data[0].编号`. For a missing match, identify the local position, value, and target column. For example, “The value `"003"` at `东仓.data[0].商品编号` does not occur in `商品目录.编号`.” Example paths use zero-based indices.

### Multi-file import cases

Apply each change independently to the three-file inventory in Section 02.

| Change | Expected result | Reason |
| --- | --- | --- |
| Split the two warehouses and catalog as shown | Pass | Records, object names, and constraints match the combined layout |
| Swap the warehouse file’s two import paths | Pass | Path order gives no precedence |
| Import the same shared library from the warehouse and catalog files | Pass | Each declaration from the same source counts once |
| Import only the catalog in the warehouse file | Name error | The warehouse file has no direct import of the library defining `库存列表` |
| Import only the shared library in the warehouse file | Name error | The named object `商品目录` is missing |
| Directly import two different files that both define `商品目录` | Name conflict | The target object is ambiguous |
| Give the catalog file only an anonymous `schema` and `data` | Name error | No object named `商品目录` is available |
| Remove product `"001"` from the imported catalog | Reference failure | Both warehouses contain that ID |

### Regression cases for current conventions

| Change to the example | Expected result | Reason |
| --- | --- | --- |
| Move `库存列表` below both warehouses in the combined file | Pass | Top-level types and objects resolve independently of declaration order |
| Rename `东仓` to `库存列表` in the combined file | Reject | An object and a type share a top-level key |
| Add `list: 库存项` alongside `schema` and `data` in `东仓` | Declaration error | The entry mixes two declaration forms |
| Rename `数量` to `data` in `库存项` and its corresponding records | Pass | Nested names do not classify top-level entries |
| Keep the original two products | Pass | Types match and IDs differ |
| Change `type` from `商品列表` to `商品` | Reject | A sequence cannot represent a single product here. Field uniqueness also requires a sequence of records. |
| Change the second ID to `"001"` | Reject | The overall type passes, but the ID violates uniqueness |
| Also omit `unique` in the preceding case | Pass | The list type permits repeated IDs |
| Include product `"001"` in both warehouses | Pass | Each warehouse checks uniqueness separately and the catalog contains the ID |
| Declare `unique: [不存在的字段]` on an empty product list | Reject | The row type must declare the field |
| Set `备注` to `null` or `""` | Pass | The union accepts both distinct values |
| Omit `备注` | Reject | A nullable field is still required |
| Set `库存` (stock count) to `true` or `"12"` | Reject | Neither value belongs to `int` |
| Set `单重kg` (unit weight) to `1` | Reject | The rules distinguish `int` from `float` |
| Set `库存` to `-1` | Pass | The draft imposes no nonnegativity constraint on stock |
| Give one row of the 2 × 3 matrix only two elements | Reject | Each inner vector must have length 3 |

### Uniqueness cases

| Overall type and data | Declaration | Expected result |
| --- | --- | --- |
| String `"aa"` | `unique: true` | Automatic pass. Characters are never checked. |
| Integer list `[1, 2, 1]` | `unique: true` | Reject. The first and last elements match. |
| Three-element vector `[1.0, 2.0, 1.0]` | `unique: true` | Reject. The first and last elements match. |
| Empty inventory list | `unique: [商品编号]` | Pass |
| Empty inventory list | `unique: [未知字段]` | Declaration error |
| Zero-length vector of inventory items | `unique: [未知字段]` | Declaration error |
| List or vector of records with equal IDs and different quantities | `unique: [商品编号, 数量]` | Reject. The product ID repeats. |
| List or vector of structs | `unique: [[商品编号, 数量]]` | Declaration error. The field list is nested. |
| Three inventory records from Section 05 | `unique: [标识]` | Pass. The complete identifiers differ. |
| Change the third product ID to `"001"` | `unique: [标识]` | Reject. The first and third identifiers match. |
| Same three rows with a repeated identifier and different quantities | `unique: true` | Pass. The complete records differ. |

### Ordering cases

Use the inventory by warehouse in Section 05 with `order: [仓库, 商品编号]` unless specified otherwise.

| Change to data or declaration | Expected result | Reason |
| --- | --- | --- |
| Use a length-3 vector of structs for the original rows | Pass | Lists and vectors use the same ordering rules |
| Swap the first two rows | Reject | Product IDs are inverted within warehouse A |
| Move the warehouse B row to the beginning | Reject | The first ordering column is inverted |
| Change the second product ID to `"001"` | Pass | All ordering columns tie. Quantity is excluded. |
| `order: [[商品编号, asc], [仓库, asc]]` | Reject | Product IDs decrease from row two to row three |
| `order: [[仓库, asc], [商品编号, asc]]` | Pass | Equivalent to two bare column names |
| `order: [仓库, [数量, desc], 商品编号]` | Pass | Quantity decreases from 12 to 5 in warehouse A |
| With those three columns, change the first quantity to 5 | Pass | Quantities tie and product IDs follow the default ascending order |
| With those three columns, change the first quantity to 4 | Reject | The increase from 4 to 5 violates descending order within the warehouse |
| `order: [[数量, desc]]` | Reject | In descending order across all rows, 5 cannot precede 8 |
| `order: [数量]` | Reject | In the default ascending order, 12 cannot precede 5 |
| `order: [数量, desc]` | Declaration error | This specifies two ascending columns. There is no column named `desc` here. |
| `order: [[desc, 数量]]` | Declaration error | The first item must name a column and the second must give a direction |
| `order: [[数量, down]]` | Declaration error | Only `asc` and `desc` are directions |
| `order: [[数量]]` or `order: [[数量, asc, nulls_last]]` | Declaration error | An explicit ordering item must be a pair. Use a bare name for the default direction. |
| Empty or single-row list with valid column declarations | Pass | There are no adjacent rows to compare |
| Empty list with `order: [[未知字段, asc]]` | Declaration error | The element type lacks this field |
| Declare `order` on an integer list, an integer vector, or a single struct | Declaration error | Only lists and vectors of structs support `order` |

### Reference cases

Use the warehouses and catalog from Section 02, the composite reference from Section 05, and the expression nodes from Section 09. Treat each row independently and keep the original declarations unless specified otherwise.

| Change to data or declaration | Expected result | Reason |
| --- | --- | --- |
| Declare the catalog after both warehouses | Pass | Target resolution is independent of declaration order |
| Use missing ID `"003"` in a row of `东仓` | Reference failure | No target value matches |
| Add a second catalog record with ID `"001"` | Uniqueness failure | Both warehouses’ references still hold |
| Keep the duplicate ID and remove `unique` from the catalog | Pass | A reference requires at least one match |
| Empty the catalog while keeping non-null product IDs in stock | Reference failure | The target column has no matching values |
| Empty `东仓` and misspell the target object or a column | Declaration error | References still need resolution for an empty sequence |
| Omit the target column name from a reference | Declaration error | Each reference requires three names |
| Set a leaf’s `left` to `null` | Pass | The field permits null. Skip only this match. |
| Omit a leaf’s `left` field | Type failure | A missing field differs from a null value |
| Set `商品编号` in `东仓` to `null` | Type failure | The type `str` excludes null |
| Point a node’s `left` to its own `id` | Reference passes, tree check fails | Existence does not imply acyclicity |
| Reference west warehouse product `"002"` when only east `"002"` and west `"001"` exist | Composite reference failure | Both components must match one target value |

### Cases distinguishing the recursion proposals

| Input or change | Expected result | Distinction |
| --- | --- | --- |
| Nest `x + x` inside another addition | `树1` fails, a general inductive tree passes | Bounded height versus arbitrary finite height |
| Give a plus sign only a left child | Ordinary binary tree passes, expression fails | Structural validity versus syntactic validity |
| Give two leaves the value x and distinct IDs | Pass | The same value may occur more than once |
| Point both child slots to one leaf | Strict tree fails | Sharing versus repeated occurrences |
| Add a separate two-node cycle alongside a valid tree | Fail | Every node must be reachable from the root |

### Serialization acceptance criteria

Reading a serialized value back should preserve type names, fields, scalar types and values, sequence order, and duplicate occurrences. In symbols, $\mathrm{decode}(\mathrm{encode}(v)) \cong v$. Preserving mapping key order, comments, quoting style, and blank lines verbatim is a separate editor capability [1].

## 11 Trade-offs and open questions

**Stabilize the table rules first, then use binary trees to explore a second way of organizing data.** Two questions guide the choice. Should a tree be allowed in any field? Do several objects need lasting references to the same node?

### Choosing among the three approaches

| Approach | Best fit | Additional rules |
| --- | --- | --- |
| A. Predefined binary tree type | A whole value is a tree accessed by paths | Fixed left and right slots, empty tree representation, node format |
| B. Inductive types | Trees, syntax terms, or nested propositions recur in many types | Type dependencies, finite construction, recursive validation |
| C. Node table | Stable node IDs, independent updates, or cross-table references | Referential integrity, incoming edge counts, reachability |

The approaches can coexist. A could supply a predefined type name whose values are later described using B. For independently addressable nodes, C can combine ID uniqueness and child reference existence with additional tree conditions.

### Candidate features and open questions

- **Dictionaries and sets.** Defer `dict` and `set`. A list of structs can hold key-value pairs, with a uniqueness constraint on the key when needed. Query tools handle deduplication and set operations.
- **Type expressions.** The current draft composes named types and requires every struct field. Inline anonymous types, tagged unions, and general recursion remain candidates.
- **Ordering.** The property `order` appears alongside `type` and `unique`. A bare column name defaults to ascending order. The explicit form `[column, direction]` could eventually take further options after the direction, such as null placement. Comparison rules for strings, nulls, and special floating-point values remain open.
- **Cross-file references.** The property `imports` brings in type definitions and named data objects. The constraint `references` uses object names to constrain column values. How to pin versions for snapshots spanning several files remains open.
- **Value equality.** The equality rules for special floating-point values must be consistent across `unique` and `references`.

### Current keywords and property names

Counting each spelling once gives **13 property names, 7 built-in type names, and 2 ordering directions**. The property `type` appears in two contexts. The table includes YAML literals to distinguish names from values.

| Position or category | Names | Meaning |
| --- | --- | --- |
| File header | `imports` | List of file paths to import |
| Data object | `schema`, `data` | Inline schema or schema file path, and the actual data |
| Schema | `type`, `unique`, `order`, `references` | Overall type, uniqueness, order, reference existence |
| Type constructors | `enum`, `union`, `struct`, `list`, `vector` | Finite enumeration, union, struct, variable-length list, fixed-length vector |
| `vector` parameters | `type`, `length` | Element type and element count |
| Built-in scalar types | `str`, `bool`, `int`, `float`, `"null"` | Type names are strings. Quote the name of the null type. |
| Built-in container types | `seq`, `map` | Check only the YAML node kind |
| Ordering directions | `asc`, `desc` | Interpreted as directions only in the second position of an ordering pair |
| YAML literals | `true`, `false`, `null` | Retain their YAML meaning. The value in `unique: true` is a boolean. |

The fields `id`, `value`, `left`, and `right` belong to the tree examples and have no general keyword status. Section 05 covers migration from earlier declarations. The table excludes proposed extensions.

### Naming recommendations

These comments review current spellings without introducing or changing keywords.

- **Keep the current spellings.** All properties are lowercase English words. The plurals `imports` and `references` describe multiple entries. The names `order` and `unique` express an ordering rule and a property of uniqueness. Both can take lists without changing their spelling.
- **Interpret names in context.** The property `schema.type` describes the whole value, while `vector.type` describes an element. Consider reserving names only in their syntactic positions so that application fields can be named `type`, `order`, or `data`. The file header needs the top-level name `imports`.
- **Keep built-in types distinct from constructors.** The types `seq` and `map` identify containers. The constructors `list` and `struct` also check elements or fields. Reusing the same names would hide that distinction.
- **Catch spelling errors early.** Consider making names case-sensitive and rejecting unknown schema properties. For example, a misspelling such as `reference` for `references` should yield an unknown-property error so that a whole constraint cannot disappear silently.
- **Limit extensions.** First settle the treatment of empty ordering lists, repeated ordering columns, and duplicate reference entries. Consider import aliases once a real use case requires two objects with the same name in scope. For future multiword properties, prefer lowercase words separated by underscores.

### Discussion note on treating type definitions as objects

> This is a design idea only. The terms `schema` and `data` below help explain type definitions. Current definitions still use constructors directly.

**A type definition can itself be viewed as an object.** In this interpretation, `schema` corresponds to the type constructor and `data` to a list of value constructors. The list describes how to build a value. Existing declarations supply the type constructor and its parameters, from which the value construction rules follow. Authors need not repeat those rules in the document.

| Type definition | Interpretation in terms of value constructors |
| --- | --- |
| `商品名` uses `enum` | Each of 毛巾, 浴巾, and 方巾 corresponds to a constructor with no arguments. |
| `库存项` uses `struct` | One constructor takes two named arguments, product ID and quantity. |
| `库存列表` uses `list` | Construct the empty list or prepend an inventory item to an existing list. These rules cover every finite length. |
| `三维向量` uses `vector` | Once element type and length are fixed, one constructor takes three floating-point values by position. |
| `可空文本` uses `union` | Strings and null are already values of this type. Each branch retains its existing construction rules. |

An untagged `union` deserves special attention. If two enumerations both contain `A`, their union still has only one `A`. Several construction rules can yield the same value, which carries no branch identity. To cover all five constructors, one could also describe `data` as a “list of value construction rules.” This interpretation requires neither enumerating all possible values nor evaluating functions.

### References and comparisons

The following sources provide background on YAML semantics, constraint design, and recursion. The file organization and keywords are specific to this draft.

- [1] [YAML 1.2.2](https://yaml.org/spec/1.2.2/), §§3.2 and 10.3. Representation graphs, equality, and core scalar resolution.
- [2] [W3C Metadata Vocabulary for Tabular Data](https://www.w3.org/TR/tabular-metadata/), §5.5. Table groups, primary keys, and foreign keys.
- [3] [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/Inductive-Types/), Chapter 7. Inductive types and binary tree construction.
- [4] [RFC 8927 JSON Type Definition](https://www.rfc-editor.org/rfc/rfc8927.html#section-5), §5. Reference cycles and validator safeguards.
