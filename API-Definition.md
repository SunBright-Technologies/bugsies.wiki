# MVP API

- `POST /bugsie[/<api-version>]`

  Returns an id for a newly generated _bugsie_. Optionally, you can define what version of the tool you want to use to generate the _bugsie_.

  This doesn't store anything in any database, it only generates a new random "seed" that will define a _bugsie_ deterministically.

- `GET /bugsie/<id>[.<format>]`

  Returns a .svg (or supported format) file defined by that id. For now we probably want to support SVG and PNG.


# Nice to have modifications

- Adding parameters when creating a _bugsie_ like colour, aggressiveness, etc. This should be backward-compatible and not modify any of the existing ids or what they generate.

  Versioning can be handled by part of the generated id, which can be used to define how the parameters are used to generate each part of the _bugsie_, and other future breaking changes.

- Returning the image in the POST call directly, to avoid having two calls when first generating it.