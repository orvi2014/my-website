---
title: "Why an API Returns an Object Instead of a One-Item Array"
description: "An API returns an object instead of an array when a single item comes back because the serializer picks the shape by count. Pin the array type."
pubDate: 2026-12-08
category: "building"
author: "Orvi"
readingTime: 8
tags: ["API design", "JSON Schema", "API drift", "XML to JSON", "REST API", "API contracts", "response shape"]
featured: false
---

An API returns an object instead of an array for one item because the serializer infers the shape from how many matching elements it sees. One match gets a bare object, and two or more get an array. The fix is to pin the collection type in the contract, so the response shape never depends on how many rows matched.

## Why Does an API Return an Object Instead of an Array for One Item?

The shape comes from the serializer's guess about repetition, not from the schema. A collection that happens to hold one element looks exactly like a single resource, so the converter has no way to tell them apart.

XML-to-JSON conversion shows this most clearly. The `xml2js` library wraps every child element in an array by default (`explicitArray: true`). Teams that set `explicitArray: false` to get tidier JSON get count-based shapes: one child becomes an object, two become an array ([xml2js on GitHub](https://github.com/Leonidas-from-XIV/node-xml2js)). Apigee's XMLToJSON policy does the same thing. It picks array or object based on whether same-named siblings repeat. Apigee provides a `TreatAsArray` option so developers can name the elements that must always become arrays ([Google Cloud Community, Apigee](https://discuss.google.dev/t/tutorial-the-treatasarray-option-in-the-xmltojson-policy/17573)). In .NET, Newtonsoft.Json's `JsonConvert.SerializeXmlNode` turns a single repeated element into an object unless the element carries `json:Array="true"` ([Newtonsoft.Json, Converting between JSON and XML](https://www.newtonsoft.com/json/help/html/ConvertingJSONandXML.htm)). PHP shows the same pattern when a SimpleXML object is passed to `json_encode`: a lone `<item>` becomes an object, and two become an array. You can reproduce it in four lines:

```php
$one = simplexml_load_string('<list><item>a</item></list>');
$two = simplexml_load_string('<list><item>a</item><item>b</item></list>');
echo json_encode($one);  // {"item":"a"}
echo json_encode($two);  // {"item":["a","b"]}
```

Every tool does some version of this. The converter reads the count, but the count describes the data, not the contract. The fix belongs in the contract, where you can write "items is always an array" and mean it.

```json
{
  "type": "object",
  "required": ["id", "items"],
  "properties": {
    "id": { "type": "string" },
    "items": {
      "type": "array",
      "items": { "$ref": "#/$defs/LineItem" }
    }
  }
}
```

```ts
// Server: the shape comes from the schema, never from how many rows matched
function serializeOrder(order: Order, lines: LineRow[]) {
  return {
    id: order.id,
    items: lines.map(toLineItem), // always an array: [], [a], [a, b]
  };
}
```

| Case | Shape to return | Reason |
| --- | --- | --- |
| Collection, 0 to n results | Array, always | The count describes the data, not the contract |
| Lookup by ID | Object | One identity, one resource |
| Legacy XML with unknown repetition | Array, set at the parser (`TreatAsArray`, `explicitArray`, `json:Array`) | The converter cannot know the cardinality |

## Isn't This Just a Badly Written Serializer?

No. Count-based inference is the default in Apigee's XMLToJSON policy and in PHP's SimpleXML-to-json_encode path, and it is one config flag away in xml2js. The bug is in the design of the inference, and JSON:API settled the question for its own format in v1.0.

JSON:API v1.0 says a logical collection must be represented as an array, even when it holds one item or none ([JSON:API v1.0 archived spec](https://jsonapi.org/format/1.0)). The rule is old, and the reasoning is written down. Teams that ignore it are making a choice, usually without noticing they've made one.

## Doesn't JSON Schema Already Catch This?

Only if you write `"type": "array"` explicitly. The `items` keyword constrains array instances and says nothing about a value that isn't an array. A schema with only `items` will accept a bare object without complaint ([JSON Schema, array reference](https://json-schema.org/understanding-json-schema/reference/array)). The validator passes, the test passes, and the consumer gets the exact shape the contract was supposed to forbid.

That's why the schema above sets `type` on the `items` property itself. A schema that passes the wrong shape gives you confidence you haven't earned. Shape checks also have to separate real type changes from noise; [JSON API Response Diff: How to Ignore Dynamic Fields Safely](https://www.robatdasorvi.com/chapters/building/cutting-noise-in-api-drift-alerts-how-apidiffguard-ignores-timestamps-ids-and-reordered-arrays) explains why reordered arrays shouldn't alert when a type flip should.

## Why Not Just Normalize It on the Client?

You can, and you should, as a defensive layer. But normalizing hides the change, and a hidden change is still a change.

```ts
// Client-side guard: tolerate the object, but do not pretend it was an array
export function asArray<T>(value: T | T[] | null | undefined): T[] {
  if (value == null) return [];
  return Array.isArray(value) ? value : [value];
}
```

The helper makes the consumer work. It also means the server's contract can drift with no error at either end. In an X growth agent I built, four hardcoded target accounts that no longer existed absorbed 88% of comment attempts for about six weeks, and every run logged success. Nothing in the pipeline was checking the thing that had changed, so the failure looked like normal operation. A count-dependent response shape has the same property: The logs look fine, the code runs, and the contract is quietly wrong.

Agents make this worse, because an agent consuming a tool result has no human reading the payload. The Model Context Protocol lets a tool declare an `outputSchema`; servers must return structured results that conform to it, and clients should validate them ([MCP specification, Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)). That only helps if the declared schema pins `"type": "array"`. A one-item object that slips past a loose schema reaches the model as a single record, and the agent reasons over it as if it were the whole list.

Detection has to happen where the shape changes. That's the gap [APIDiffGuard](https://apidiffguard.com) is built around. It monitors API responses, detects schema drift, and compares versions, and that is the layer where a change in a field's type, like array to object, belongs: in a drift check, before a consumer files a bug report. The diff engine lives in the open-source repo as the MIT-licensed `@apidiffguard/diff` package (`packages/diff-engine`), and a free JSON diff tool needs no login. Snapshot testing and schema diffing catch this in different ways, and [API Snapshot Testing vs Schema Diffing for Drift](https://www.robatdasorvi.com/chapters/building/api-snapshot-testing-vs-schema-diffing-for-drift) compares the two. A diff can tell you the shape changed. It can't tell you whether a consumer's code handles the new shape. That part still takes a person reading the code.

## Why Doesn't Anyone Fix the Contract?

Because fixing the shape breaks every consumer who learned the object, while leaving it alone only breaks the consumers who never learned it. The one-item object works for any client that branches on `Array.isArray`, and the team gets to call the API stable.

The incentives keep the bug alive. Pinning the array changes the single-result response, which is the case most likely to show up in a demo, a fixture, or a support ticket. Leaving it alone costs nothing visible until a client that assumed an array reads `.length` on an object, gets `undefined`, and a `for` loop bounded by it runs zero times without raising an error. The gap is social. Nobody wants to be the person who files the breaking-change ticket for an array. If you do pin it, record the change as intended so the drift history survives it; [Accept an Intended API Schema Change Without Losing History](https://www.robatdasorvi.com/chapters/building/accept-an-intended-api-change-without-losing-drift-history) covers that workflow.

Stripe handles collections well. Its list responses are objects with a `data` array and a `has_more` flag ([Stripe, API pagination](https://docs.stripe.com/api/pagination)), and the wrapper leaves room for metadata like `has_more` alongside the list. Wrapping a collection in an object is a sound design, and that deserves credit. The defect is switching between object and array depending on the count. A list endpoint should always return the same wrapper, and a lookup endpoint should always return one resource. The number of matches should change what's inside the response, never its type.

## What Changes If the Array Is Pinned?

Clients stop checking whether a field is an array before iterating it, and `asArray` becomes a leftover instead of a load-bearing wrapper. Review of new endpoints checks cardinality along with field names. Every list field gets `type: array` in the schema, and every example payload includes a zero-item case and a one-item case. Your team's drift review treats an object-where-array-was as a breaking change, not a cosmetic one.

The payoff is boring, which is the point. A one-item order returns `"items": [ {...} ]`, same as a fifty-item order, and the consumer never finds out the server was ever ambiguous about it.