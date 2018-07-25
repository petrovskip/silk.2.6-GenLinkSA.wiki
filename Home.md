# silk.2.6-GenLinkSA
## Related Publications
Learning Expressive Linkage Rules from Sparse Data. Petar Petrovski and Christian Bizer. Under review at the Semantic Web Journal (SWJ), 2018.
## Running Example
We provide three running examples: phones, headphones and tvs. Running any of the examples is a two step process.

First prepare the matching project by copying one of the example projects found in silk.2.6-GenLinkSA/silk-learning/src/main/resources/to the silk working directory. In Linux/Mac systems the default working directory is installed on ~/.silk, and on Windows C:\Users\<Username>\.silk. For preparation of other silk projects please see the [Silk framework wiki](https://github.com/silk-framework/silk/tree/master/doc).

Next run silk.2.6-GenLinkSA/silk-workspace/src/main/scala/de/fuberlin/wiwiss/silk/workspace/scripts/CrossValidation.scala to perform a cross validation experiment (_**java CrossValidation.scala**_). As of now changes of the experiment can be done in the script itself. We are working on a version that could be parametrized.
### Phones matching task
The silk project for the phones matching task can be found silk.2.6-GenLinkSA/silk-learning/src/main/resources/phones.
### Headphones matching task
The silk project for the headphonesphones matching task can be found silk.2.6-GenLinkSA/silk-learning/src/main/resources/headphones.
### TVs matching task
The silk project for the tvs matching task can be found silk.2.6-GenLinkSA/silk-learning/src/main/resources/tvs.

## Common questions