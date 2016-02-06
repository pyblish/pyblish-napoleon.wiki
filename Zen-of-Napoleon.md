> *Pyblish is about validation and visualisation*

<br>

Below are a number of guiding principles for working and developing with publishing in Pyblish.

<br>
<br>
<br>

# Guiding Principles

1. Publishing is idempotent
2. Origin is immutable

> Publishing is idempotent

Publishing only read data and does not change it. When used this way, they are considered safe. That is, they can be called without risk of data modification or corruption — calling it once has the same effect as calling it 10 times, or none at all. Additionally, publishing is idempotent, which means that making multiple identical requests ends up having the same result as a single request.

> Origin is immutable

This means that the source of any publish should remain untouched following any publish. This is so that the origin may be referenced at a later time which in turn facilitates reproducibility and consistency. Reproducibility in the form of anyone being able to return to the origin at any point and continue working or make changes and consistency as any reference following a publish to an origin that is no longer true to it's published state is as good as no reference being available at all.