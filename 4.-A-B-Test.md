`florest` supports A/B Testing. 

A/B testing (also known as split testing or bucket testing) is a method of comparing two or more versions of a webpage or app against each other to determine which one performs better. A/B testing is essentially an experiment where two or more variants of a page are shown to users at random, and statistical analysis is used to detemine which variation performs better for a given conversion goal. Refer [wikipedia](https://en.wikipedia.org/wiki/A/B_testing) for more details.

In `florest` for the same URL, users can have multiple workflows defined for different bucket ID. A/B tests consists of multiple experiments defined by bucket IDs. A resource can have only one experiment at a time and that experiment must be registered with the resource using [RegisterBucketMapping](../blob/master/src/core/service/service_register.go#L26).

So, when sending request to a `florest` resource, if user wants to do A/B, he/she should add a header `buckets` which is a map

```json
{
   "exp1": "exp1Value",
   "exp2": "exp2Value"
}
```

If `exp1` is registered with the resource, `exp1Value` will be used as the `bucketId` in `version` and workflow mapped with that version will be executed. If `exp2` is registered with the resource, `exp2Value` will be used as the `bucketId` and so..on.

Even a resource can have only one experiment, but still the header `buckets` is declared a `Map`. The reason for that is we can define experiments either at the workflow level or at the node level. If a workflow has two experiments, one at the workflow level and another at some node level, lets say a decision node, if the header `buckets` is not a map, then user has to use a different field or header to get the node experiment value, which we are trying to avoid. We would like our users to use the same header `buckets` for defining all their experiments and so, its a map.


