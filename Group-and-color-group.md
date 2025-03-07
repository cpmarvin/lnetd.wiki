For now the color group in node topology is hardcoded here:

`web_app/data_v2/static/lnet_d3js.js:  groups = groups.data(d3.nest().key(function(d) { return d.name.split('-')[2] }).entries(nodes) , function(dd) { return dd.key })`

it can be change by modifying `d.name.split('-')[2]`

For aggregated and nested aggregate the grouping is done in the python backend: 

@blueprint.route("/topology_nested_aggregated") && @blueprint.route("/topology_nested") 
        `df["source"] = df.apply(lambda row: row["source"][:2], axis=1)`
        `df["target"] = df.apply(lambda row: row["target"][:2], axis=1)`

it can be changed by modifying row["source"][:2] and row["target"][:2]