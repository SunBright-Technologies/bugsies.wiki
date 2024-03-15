# MVP API

- `POST /bugsie`

  Returns an id for a newly generated bugsie. 

  This doesn't store anything in any database, it only generates a new random "seed" that will define a bugsie deterministically.

- `GET /bugsie/<id>[.<format>]`

  Returns a .svg (or supported format) file defined by that id. For now we probably want to support SVG and PNG.


# Nice to have modifications

- Adding parameters when creating a bugsie like colour, aggressiveness, etc. This should be backward-compatible and not modify any of the existing ids or what they generate.

  Versioning can be handled by part of the generated id, which can be used to define how the parameters are used to generate each part of the bugsie, and other future breaking changes.

- Returning the image in the POST call directly, to avoid having two calls when first generating it.