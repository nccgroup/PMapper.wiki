## Installation

On a host with Python 3 and `pip` installed, you can install PMapper with the following shell command:

```bash
pip install principalmapper
```

You will also need to install Graphviz, available for Windows/MacOS/Linux (https://graphviz.org/download/).

## Graphing an AWS Account

To perform analysis with Principal Mapper, we need to create a Graph that represents an AWS account. This requires credentials. For PMapper, this should work similarly if not the same as using the AWS CLI. For example, I've used `aws --profile skywalker configure` to set up a profile with access keys for an IAM User. When calling PMapper, all I have to do is use the `--profile skywalker` argument.

Once I have my credentials set up, I can use the `graph` subcommand which has yet another subcommand, `create`, to actually create the Graph.

```bash
pmapper --profile skywalker graph create
```

## Running Queries

asdf

## Visualizing

asdf
