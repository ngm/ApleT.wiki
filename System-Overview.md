[[images/aplet-system-overview.jpg]]￼

# SPLE and Variability Management

Software product line engineering is a systematic approach to achieving
software reuse. It aims to minimise the overheads incurred when building a
family of software products that have significant shared features yet various
differences. SPLE and its reuse-oriented methodology has many advantages, both
financial and technical, and industrial case studies document the successes it
can bring.

The idea of software product families was first documented by Parnas. SPLE has
been researched in increasing depth over the past two decades. Its use in
industry has also increased, beginning with larger businesses such as Boeing,
Hewlett-Packard, and LG, and latterly making inroads into smaller enterprises
such as Salion. However, due to its relative newness and its
perceived overheads it is not yet in widespread use in small- to medium-sized
enterprises (SMEs). Efforts exist to bring the benefits of SPLE to
companies less able to accept its large up-front analysis times.

SPLE is traditionally split into two main processes: domain engineering and
application engineering. In domain engineering the scope of the
domain of the product family is defined, and common and variable parts across
all product instantiations are identified. The commonalities and variabili-
ties are represented in a variability model. Application engi- neering is where
concrete product instantiations are produced from the assets and models that
have been produced in the domain engineering process. This requires the
production of a configuration specification of the variability model, which
defines the features to be included (and excluded) from the product in
question. A transformation process must then take place, mapping the assets and
the configuration specification into a concrete product.

## SPLE Methodologies: 

There are three ways in which an organisation can undertake product line
engineering: proactive, extractive, and reactive.  The proactive approach in-
volves complete domain analysis and variability management being performed in
advance of any application engineering. In many small- to medium-sized
enterprises the large upfront costs of this approach mean it is not viable. In
contrast, the reactive approach involves creating and updating the product line
as and when new members of the family appear. Extensive domain analysis is
avoided, and time can be saved. The extractive approach involves bootstrapping
a product line by taking existing products as the base for the core assets. The
extractive and reactive approaches can be used in conjunction.

## Variability modelling: 

In a variability or feature model, constraints are introduced on how a combination of features can be selected for a product derivation. 

Mandatory features. Mandatory features are denoted by a filled circle on the
feature tree. Mandatory features must be included in a product derivation. As
such, they are core components in the product line, shared across all
derivations. Authentication is a mandatory feature in the PEP.

Optional features. Optional features are denoted by an unfilled circle on the
feature tree. They can be included in product derivations if chosen, but do not
have to be. Mentors is an optional feature in the PEP.

Alternative features. Alternative features provide a set of features from which
one can be chosen. They are mutually ex- clusive. PassThrough and FormsBased
are alternative features of Authentication in the PEP.

Or features. Or features provide a set of features from which one or more can
be chosen.

Requires constraint. A requires constraint provides a link between between
features on two separate branches of the feature tree. The selection of one
feature requires that another feature must also be chosen. Linked Mentors =⇒
Mentors is a contraint in the PEP.

Excludes constraint. An excludes constraint stipulates that a certain feature
can only be selected if a particular other feature is excluded from the
selection.
