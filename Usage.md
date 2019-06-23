# JSON-API Configuration

```python
from jsonapi_client import Session, Filter, ResourceTuple
url = "http://localhost:4000/api/"
models_schema = {
    'job_scripts': {
        'properties': {
            'title': {'type': 'string'},
            'language': {'type': 'string'},
            'code': {'type': 'string'},
            'path': {'type': 'string'},
            'defined-at-runtime': {'type': 'boolean'},
            'code-strategy': {'type': 'string'}
        }
    },
    'job_templates': {
        'properties': {
            'title': {'type': 'string'},
            'user-params': {
                'type': 'object',
                'properties': {
                    'interscity': {
                        'type': 'object',
                        'properties': {
                            'capability': {'type': 'string'},
                            'sql_queries': {'type': 'string'}
                        }
                    }
                }
            },
            'define-schema-at-runtime': {'type': 'boolean'},
            'job-script': {'relation': 'to-one', 'resource': ['job-script']}
        }
    },
    'processing_jobs': {
        'properties': {
            'uuid': {'type': 'string'},
            'job-state': {'type': 'string'},
            'log': {'type': 'string'},
            'job-template': {'relation': 'to-one', 'resource': ['job-template']}
        }
    }
}
s = Session(url, schema=models_schema)
```

# Script and Template definition

```python
script = s.create('job_scripts')
script.title = "SQL Query Script"
script.language = "python"
script.code = "empty"
script.path = "interscity_sql_script.py"
script.defined_at_runtime = True
script.code_strategy = "Elixir.DataProcessorBackend.InterSCity.ScriptSamples.SqlQuery"
script.commit()
script_id = script.id
template = s.create('job_templates')
template.title = "Traffic Metrics - SQL Query"
template.user_params = {
    'schema': '',
    'functional': '',
    'interscity': {
        'capability': 'city_traffic',
        'sql_queries': queries
    }
}
template.define_schema_at_runtime=True
template.job_script_id=script_id
template.commit()
template_id = template.id
```

# ProcessingJob Creation
```python
hd = {'Accept': 'application/vnd.api+json', 'Content-Type': 'application/vnd.api+json'}
endpoint = url + "job_templates/{0}/schedule".format(template_id)
r = requests.post(endpoint, headers=hd)
job_id = r.json()['data']['id']
```

# ProcessingJob Execution
```python
endpoint = dataprocessor_url + '/api/processing_jobs/{0}/run'.format(job_id)
hd = {'Accept': 'application/vnd.api+json', 'Content-Type': 'application/vnd.api+json'}
r = requests.post(endpoint, json={'processing_job_id': job_id}, headers=hd)
```