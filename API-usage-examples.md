Brassica Information Portal exposes an API which allows to access individual database
records (see [documentation](https://bip.earlham.ac.uk/api_documentation)) and as
such provides low-level building blocks for creating API clients for complex real-world
scenarios. Below we provide a few examples of such clients built for common use cases.
It should be noted that these scripts are not meant to be generic, all-purpose clients
for the BIP API. Rather, their purpose is to demonstrate how to prepare your own scripts,
matching specific user requirements.


## Fetching trait scoring

In order to fetch trial scoring data the following [script](https://github.com/TGAC/brassica/blob/trial-analysis-script-york/public/client_example/trial_analysis_YorkAT.rb) can be used.

```bash
$ ruby trial_analysis_YorkAT.rb trial-name api-key > output.tsv
```

## Trait scoring submission

Another [script](https://github.com/TGAC/brassica/blob/master/public/client_example/bip_client_example.rb)
allows to submit trial scoring without the need to use interactive forms. Submission data needs to be prepared as
a CSV file (see [example](https://github.com/TGAC/brassica/blob/master/public/client_example/tocopherols.csv)).

```bash
$ ruby bip_client_example.rb csv-input-file api-key
```
