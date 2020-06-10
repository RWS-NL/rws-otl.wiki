# Schacl

We use  [apache jena ](https://jena.apache.org/) library. You can find documentation of shacl in Jena library [hier](https://jena.apache.org/documentation/shacl/index.html).

For more information over schacl you can go to this [link](https://book.validatingrdf.com/bookHtml011.html).

## Check your instalation
After clone this repository in git. Go to root directory of this repository in a command line program en run this:
 
>  ` ./tools/apache-jena/bin/shacl -version`

If the result is this your installation is correct.
> `Jena:       VERSION: 3.15.0
> Jena:       BUILD_DATE: 2020-05-15T12:41:34+0000`

 ## Run schacl
Go to the root of this installation. and run this:

> `<Root of airbim-otl-git>/tools/apache-jena/bin/shacl v -s <path to your scacl file> -d <path to your mode file>` 

For example you can run this:

> `./tools/apache-jena/bin/shacl v -s shacl/validation_shape.ttl -d ontology/otl-concepten.ttl `

The output of this example is:

> `@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
> @prefix sh:    <http://www.w3.org/ns/shacl#> .
> @prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
> @prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .`
> 
> [ a            sh:ValidationReport ;
>   sh:conforms  true
> ] .`
