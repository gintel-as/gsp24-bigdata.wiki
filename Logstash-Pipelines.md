# Logstash Pipelines

Logstash supports multiple pipelines running independently. This is important when taking in multiple data sources simultaneously. Consult [logstash documentation here](https://www.elastic.co/guide/en/logstash/current/index.html) for a more in-depth explanation.

## Pipeline format

Pipelines can be divided into input, filter and output.

### Input

A typical logstash.conf input might look like this

```
input {
   file {
    mode => "read"
    path => "/usr/share/path/to/data/*"
    file_completed_action => "log"
    file_completed_log_path => "/usr/share/logstash/logstash_completed.log"
  }
}
```

This specifies where to read in the files, and where to log the completed files to avoid repeat logging. If files are to be transfered over TCP it might look more simple like below

```
input {
  tcp {
    port => 5044
  }
}
```

### Filter

The filter is the logic performed on the data to correctly label the fields and the data types contained. Most commonly on more complex logs where the fields should be extracted grok, a regex pattern matcher is used. If the logs are just to be stored no filter is necessary. Below is an example filter for the adapter log.

```
filter {
    grok {
      match => { "message" => ["\A%{TIMESTAMP_ISO8601:timestamp}%{SPACE}%{LOGLEVEL:log_level}%{SPACE}\[%{DATA:class}]\[%{SYSLOGHOST:thread}]%{SPACE}%{WORD:sessionID}%{SPACE}%{GREEDYDATA:log_message}",
                               "\A%{TIMESTAMP_ISO8601:timestamp}%{SPACE}%{LOGLEVEL:log_level}%{SPACE}\[%{DATA:class}]\[%{SYSLOGHOST:thread}]%{SPACE}%{GREEDYDATA:log_message}"]}
    }

    date {
      match => ["timestamp", "yyyy-MM-dd HH:mm:ss.SSS"]
      target => "time_parsed"
      timezone => "+02:00"
    }
    
    mutate {
      convert => {
            "response_time" => "float"
        }
      remove_field => ["message","version", "chargeClass", "event.original"]
    }
}
```
In the example above, a grok filter is used to match each message in the ingested data. Any number of filters can be used, and the system will attempt to match each line of the log with each filter until one works. The different capitalized words are the grok keywords that are being sought out. A [full list of grok patterns can be found here](https://docs.mezmo.com/telemetry-pipelines/using-grok-to-parse). The word after represents the field name. To develop the grok filter, the [grok debugger](https://grokdebugger.com/) is very useful.

The timestamp used in kibana by default is called @timestamp which is the time at which the data is ingested. Applying the date filter lets you parse a field to the date format and match the timezone. This means that when viewing the data the parsed time can be used as the timestamp. The mutate convert field is used to change fields before they are imported into the system. Its common to remove certain fields such as the message or version. These are usually quite large and contain useless information.

### Output

The output looks largely the same. Below is a common example.

```
output {
  elasticsearch {
    index => "access_logs"
    hosts=> "${ELASTIC_HOSTS}"
    user=> "${ELASTIC_USER}"
    password=> "${ELASTIC_PASSWORD}"
    cacert=> "certs/ca/ca.crt"
  }
}
```
Index represents the index you want to output to. Note its possible to add fields such as date to this if there should be a new index for each day. The host, user, password and cacert are used to authorize. Note the index can **NOT** contain capital letters.

## Adding the pipelines to the elk stack

After the pipeline has been created typically in a `logstash_pipelines` folder, it needs have the path of the pipeline translated in the dockerfile so the system can find it. In the `docker-compose.yml` file it needs to be added under volumes.

### docker-compose.yml
```
  logstash01:
    volumes:
      - ./elk/logstash_pipelines/example_1_pipeline.conf:/usr/share/logstash/config/example_1_pipeline.conf:ro
      - ./elk/logstash_pipelines/example_2_pipeline.conf:/usr/share/logstash/config/example_2_pipeline.conf:ro

```

After this step grab the system url found after the colon, and add it to the `pipelines.yml` and the `logstash.conf` depicted respectively below

### pipelines.yml

```
- pipeline.id: example-one-pipeline
  path.config: "/usr/share/logstash/config/example_1_pipeline.conf"

- pipeline.id: example-two-pipeline
  path.config: "/usr/share/logstash/config/example_2_pipeline.conf"
```

### logstash.conf

```
input {
  pipeline {
    address => ["example-one-pipeline", "example-two-pipeline"]
  }
}
```