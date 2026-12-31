# Use Grafana As The UI
SkyWalking provides [PromQL Service](../../api/promql-service.md), [LogQL Service](../../api/logql-service.md) and [TraceQL Service](../../api/traceql-service.md). You can choose [Grafana](https://grafana.com/) 
as the SkyWalking UI. About the installation and how to use please refer to the [official document](https://grafana.com/docs/grafana/v9.3/).

Notice <1>, Gafana is [AGPL-3.0 license](https://github.com/grafana/grafana/blob/main/LICENSE), which is very different from Apache 2.0.
Please follow AGPL 3.0 license requirements.

Notice <2>, SkyWalking always uses its native UI as first class. All visualization features are only available on native UI.
Grafana UI is an extension on our support of PromQL APIs. We don't maintain or promise the complete Grafana UI dashboard setup.

The [SkyWalking Showcase](https://github.com/apache/skywalking-showcase) runs Grafana with the setup this document
describes. Its data sources are in
[datasources.yaml](https://github.com/apache/skywalking-showcase/blob/main/deploy/platform/docker/config/grafana/datasources.yaml)
and its dashboards, General Service, General Relation, Service Mesh, Virtual-Database, Log, SkyWalking Trace, Zipkin
Trace and OTLP Trace, are JSON files in
[deploy/platform/config/grafana/dashboards](https://github.com/apache/skywalking-showcase/tree/main/deploy/platform/config/grafana/dashboards),
which you can import as a starting point. Each dashboard picks its data sources by name: `SkyWalkingPromQL`,
`SkyWalkingLogQL`, `SkywalkingTraceQL`, `ZipkinTraceQL` or `OTLPTraceQL`. Give your data sources the same names, or
change the dashboard's data source variable after importing it.

## Configure Data Source
### Prometheus Data Source
In the data source config panel, choose the `Prometheus` and set the url to the OAP server address, the default port is `9090`.
<img src="../../../../../../_assets/6abfa798201be6a86e09d055.webp"/>

### SkyWalking Data Source
Before you start, please install the [SkyWalking data source plugin](https://github.com/apache/skywalking-grafana-plugins).
In the data source config panel, choose the `SkyWalking` and set the url to the OAP server `graphql` service address, the default port is `12800`.
<img src="../../../../../../_assets/3578ef31265a3ad46d76f741.webp"/>

### Loki Data Source
In the data source config panel, choose the `Loki` and set the url to the OAP server address, the default port is `3100`.
<img src="../../../../../../_assets/6d1e05feb4d757fd9adead00.webp"/>

### Tempo Data Source
In the data source config panel, choose the `Tempo` and set the url to the full OAP trace API address, including the context path. The default port is `3200`, for example `http://<oap-host>:3200/skywalking` for SkyWalking native trace, `http://<oap-host>:3200/zipkin` for Zipkin trace, or `http://<oap-host>:3200/otlp` for natively stored OTLP trace.
The SkyWalking native trace API context path is `/skywalking`, the Zipkin trace API context path is `/zipkin`, and the OTLP trace API context path is `/otlp`.
You can customize them via `SW_TRACEQL_REST_CONTEXT_PATH_SKYWALKING`, `SW_TRACEQL_REST_CONTEXT_PATH_ZIPKIN` and `SW_TRACEQL_REST_CONTEXT_PATH_OTLP` respectively. If you customize a path, use the customized path in the Grafana Tempo data source URL.
The OTLP data source serves the spans `receiver-otel` stores with `otlpTraceStorage: otlp`, the default, see [OpenTelemetry Trace Format](otlp-trace.md).

***Notice:*** The feature requires version `Grafana 12 or later`. And require disabling the Streaming option for the Tempo data source in the following configuration.

***Notice:*** OR (`||`) is not supported in TraceQL. Grafana's query builder emits `{(a || b)}` when several values of one
filter are selected, so select one value per filter; a query with `||` is refused with `400 OR (||) is not supported`.
The supported TraceQL subset is listed in [TraceQL Service](../../api/traceql-service.md#details-of-supported-traceql).
<img src="../../../../../../_assets/466c51679dfd8113a2ca7439.webp"/>

#### SkyWalking Native Trace
<img src="../../../../../../_assets/2c6e8a5ae2a4f50c0235e9a8.webp"/>

#### Zipkin Trace
<img src="../../../../../../_assets/079e68a09ef2ae8a4a9ad823.webp"/>

#### OTLP Trace
Same as the Zipkin trace, with the URL `http://<oap-host>:3200/otlp`, for example a data source named `OTLPTraceQL`.
The `/otlp` data source is enabled by `SW_TRACEQL_ENABLE_DATASOURCE_OTLP`.

## Configure Metric Dashboards

### Dashboards Settings
The following steps are the example of config a `General Service` dashboard:
1. Create a dashboard named `General Service`. A [layer](../../../../oap-server/server-core/src/main/java/org/apache/skywalking/oap/server/core/analysis/Layer.java) is recommended as a dashboard.
2. Configure variables for the dashboard:
<img src="../../../../../../_assets/3b572fbe810cfd12ff1d8434.jpg"/>
After configure, you can select the service/instance/endpoint on the top of the dashboard:
<img src="../../../../../../_assets/c8fdfd48c3b0df8216e95282.jpg"/>

### Add Panels
The following contents show how to add several typical metrics panels.
General settings:
1. Chose the metrics and chart. 
2. Set `Query options --> Min interval = 1m`, because the metrics min time bucket in SkyWalking is 1m.
3. Add PromQL expressions, use the variables configured above for the labels then you can select the labels value from top.
   **Note: Some metrics values may be required calculations to match units.**
4. Select the returned labels you want to show on panel.
5. Test query and save the panel.

#### Common Value Metrics
1. For example `service_apdex` and `Time series chart`.
2. Add PromQL expression, the metric scope is `Service`, so add labels `service` and `layer` for match.
3. Set `Connect null values --> Always` and `Show points --> Always` because when the query interval > 1hour or 1day SkyWalking return 
   the hour/day step metrics values.
<img src="../../../../../../_assets/3074eeb5afb8e076f84db8f7.webp"/>
#### Labeled Value Metrics
1. For example `service_percentile` and `Time series chart`.
2. Add PromQL expressions, the metric scope is `Service`, add labels `service` and `layer` for match.
   And it's a labeled value metric, add `labels='0,1,2,3,4'` filter the result label, and add`relabels='P50,P75,P90,P95,P99'` rename the result label.
3. Set `Connect null values --> Always` and `Show points --> Always` because when the query interval > 1hour or 1day SkyWalking return
   the hour/day step metrics values.
<img src="../../../../../../_assets/41fd7a475b3c184ebe8d08da.webp"/>

#### Sort Metrics
1. For example `service_instance_cpm` and `Bar gauge chart`.
2. Add PromQL expressions, add labels `parent_service` and `layer` for match, add `top_n='10'` and `order='DES'` filter the result.
3. Set the `Calculation --> Latest*`.
<img src="../../../../../../_assets/88bd11cef59e2a590e69ef4c.webp"/>

#### Sampled Records
Same as the Sort Metrics.

## Configure Topology Dashboards

### Dashboards Settings
For now, SkyWalking support `General Service` and `Service Mesh` topology dashboards, the layer is `GENERAL` and `MESH` respectively.
The following configuration can reuse the above `General Service` dashboard and add a new variable `Plugin_SkyWalking` for the dashboard:
<img src="../../../../../../_assets/aaaa60040e9d20ec53ab9cf1.webp"/>

### Add Topology Panel
1. Chose the Node Graph chart.
2. Set `Layer` and `Service` by the variables. If you want to show all services in this layer, set `Service` empty.
3. Set `Node Metrics` and `Edge Metrics` which you want to show on the topology.
<img src="../../../../../../_assets/242c12c100ed3472790c7fe0.webp"/>

## Configure Log Dashboard
### Dashboards Settings
The following steps are the example of config a log dashboard:
1. Create a dashboard named `Log`.
2. Configure variables for the dashboard:
<img src="../../../../../../_assets/44c5b931653318df6652b28a.webp"/>
3. Please make sure `service_instance` and `endpoint` variable enabled `Include All` option and set `Custom all value` to * or blank (typed by space button on the keyboard):
<img src="../../../../../../_assets/053f3e501830a208d509d67b.webp"/>
4. `Tags` variable is a little different from others, for more details, please refer [Ad hoc filters](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/filter-group-by/), which Grafana 13.1 renamed to `Filter and Group by`:
<img src="../../../../../../_assets/2c3fe801fe043fd1e76532d2.webp"/>
5. After configure, you can select log query variables on the top of the dashboard:
<img src="../../../../../../_assets/dd15934adbf1a58099e24820.webp"/>

### Add Log Panel
The following steps show how to add a log panel.
1. Choose `Logs` chart.
2. Set the `Line limit` value (The max number of logs to return in a query) and `Order` value (Determines the sort order of logs).
3. Add LogQL expressions, use the variables configured above for the labels and searching keyword.
`service_instance` & `endpoint` variable ref should use raw [variable-format-options](https://grafana.com/docs/grafana/latest/dashboards/variables/variable-syntax/#advanced-variable-format-options)
to prevent it value be escaped.
4. Test query and save the panel.
<img src="../../../../../../_assets/859af8b8c6702bd0abfc4395.webp"/>

## Configure Relation Dashboards
### Dashboards Settings
The following steps are the example of config a `General Relation` dashboard:
1. Create a dashboard named `General Relation`.
2. Configure variables for the dashboard:
   <img src="../../../../../../_assets/567779a4401d13689a901111.webp"/>
   After configure, you can select the service/instance/endpoint and the dest service/instance/endpoint on the top of the dashboard:
   <img src="../../../../../../_assets/8d4772d5cb5ee4771a2301a5.webp"/>
### Add Relation Metrics Panel
The following contents show how to add relation metric panels.
1. Chose the metrics and chart.
2. Set `Query options`, `Connect null values`, `Show points` and `Returned Labels`. Please refer `Configure Metric Dashboards` part.
3. Add PromQL expression, For all scopes, set `Layer`, `Dest Layer`, `Service` and `Dest Service` by the variables. For service instance relation scope, extra set `Service Instance` and `Dest Service Instance`.
For endpoint relation scope, extra set `Endpoint` and `Dest Endpoint`.
4. Test query and save the panel.
<img src="../../../../../../_assets/ff0f812b7b782fb96c2aa85f.webp"/>

## Configure Trace Dashboard
### SkyWalking Native Trace
#### Dashboards Settings
The following steps are an example of configuring a `Trace` dashboard for SkyWalking native trace:
1. Go to the `Explore` page, select the `Tempo` data source named `SkyWalkingTraceQL` (the name you configured). Add it to the dashboard and save it as `SkyWalking Trace`.
<img src="../../../../../../_assets/0941cd58e0d42cf5261b1e2d.webp"/>
2. Configure variables for the dashboard:
***Notice:*** The variables (Service/Instance/Endpoint) querying leverage the Prometheus data source `SkyWalkingPromQL(DS_SW_Prometheus)`.
<img src="../../../../../../_assets/c11a91ed8b11a9692833f98d.webp"/>
3. If you want the Service/Instance/Endpoint variables to support the `All` option,
enable `Allow custom values` and set `Custom all value` to `*` so it matches the backend wildcard.
<img src="../../../../../../_assets/a27b182559944c7770a292e5.webp"/>

#### Add Trace Panel
The following steps show how to add a trace panel for SkyWalking native trace.
1. Choose `Table` chart or edit your saved panel.
2. Set `Query type` to `Search` and set the query condition to variables, such as `Service Name` to `$Service`.
3. Set other query conditions if needed.
4. Test query and save the panel.
<img src="../../../../../../_assets/af57c80624de5615ef08d6af.webp"/>
5. If you click the trace ID on the trace panel, it will jump to the explore page and show the trace details.
<img src="../../../../../../_assets/a2b86aa9da22b0a3c6afd2b8.webp"/>

### Zipkin Trace
Same as the SkyWalking native trace, but use the Zipkin Tempo data source you configured.
The following are the variables and trace panel configuration screenshots for Zipkin trace:
<img src="../../../../../../_assets/3ef99ff22de3d55be660b965.webp"/>
<img src="../../../../../../_assets/d43bba1ee32d2ea73760372e.webp"/>

### OTLP Trace
The following steps are an example of configuring a `Trace` dashboard for the OTLP traces stored natively, using the
`OTLPTraceQL` data source configured in [OTLP Trace](#otlp-trace). The showcase's
[trace-otlp.json](https://github.com/apache/skywalking-showcase/blob/main/deploy/platform/config/grafana/dashboards/trace-otlp.json)
is this dashboard.
1. Go to the `Explore` page, select the `OTLPTraceQL` data source, add it to the dashboard and save it as `OTLP Trace`.
2. Add an `Ad hoc filters` variable named `filters` on the `OTLPTraceQL` data source. A viewer adds conditions from
   drop-downs, for example `resource.service.name`, `name`, `resource.service.instance.id`, `kind`, `status` or a span
   attribute such as `span.http.request.method`, and Grafana adds them to the panel's query. The values listed for a
   key are those of the spans the other filters match, so add `resource.service.name` first and `name` lists that
   service's span names. Services are listed by the name OAP stores them under, `group::name` when
   [service grouping](otlp-trace.md#service-group) is on. Only the `=` operator is supported; `!=` and the regex
   operators are refused.
3. Add `Text box` variables `min_duration` and `max_duration`, for example `100ms` or `1s`.
4. Choose `Table` chart, set `Query type` to `Search`, add a `Duration` condition `>` `$min_duration` and another `<`
   `$max_duration`, test the query and save the panel. An empty duration box adds no condition.

The `Service` and `Name` columns of the panel are those of each trace's root span, so a trace that matches the
filters may be listed under the service that started it. Expand a row to see the matched spans, or click the trace ID
to open the whole trace.

## Preview in the Showcase
The `grafana` feature of the [SkyWalking Showcase](https://skywalking.apache.org/docs/skywalking-showcase/next/readme/) sets up Grafana with the data sources above and dashboards for the `General` and `Service Mesh` layers, logs and traces. It is at http://localhost:3000 on Docker Compose, and on Kubernetes after `kubectl -n skywalking-showcase port-forward svc/grafana 3000:3000`.
Deploy it on your own machine, or let your AI coding agent deploy it with the [Showcase skill](https://skywalking.apache.org/get-started/#showcase-skill).

Notice, the Showcase doesn't provide all setups, as our monitoring targets expand fast. It is for helping you understand the above documents only.
