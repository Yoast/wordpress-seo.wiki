Due to the Yoast SEO indexable project using an entirely new namespaced Dependency Injection architecture, we've had to change some of our Schema API. All your existing integrations still work as we've made them backwards compatible, but we ask that you please update to the new code when you can. In this post I will explain the changes we made.

Overall, there are four important changes:

* We've changed the interface from a PHP interface to an abstract class.
* Schema IDs for existing pieces should be gotten from a new helper class `ID_Helper`.
* We've changed how you generate Schema image tags.
* If you were extending our existing classes, they have moved.

## `WPSEO_Graph_Piece` becomes `Abstract_Schema_Piece`

If you were implementing your own graph pieces and adding them with the , you probably had something like this:

```php
class YoastCon implements \WPSEO_Graph_Piece {
```

You should replace this with:

```php
class YoastCon extends \Yoast\WP\SEO\Generators\Schema\Abstract_Schema_Piece {
```

The function signatures have _slightly_ changed: both the `is_needed` and the `generate` function now have a required parameter called `$context` of type `Meta_Tags_Context`. The full namespace for that type is `\Yoast\WP\SEO\Context\Meta_Tags_Context`.


## `WPSEO_Schema_IDs` becomes `ID_Helper`

The Schema ID helper class has moved, it's now called `ID_Helper`, full namespace `Yoast\WP\SEO\Helpers\Schema\ID_Helper`. This is simply a case of importing that class and then search & replacing all your code, so `WPSEO_Schema_IDs::PERSON_LOGO_HASH` becomes `ID_Helper::PERSON_LOGO_HASH`.

## `WPSEO_Schema_Image` changes

Instead of doing this:

```php
$image_helper = new \WPSEO_Schema_Image( $context->canonical . '#product_image' );
schema_image  = $image_helper->generate_from_attachment_id( $attachment_id );
```

Now add this import statement at the top of your code:

```php
use Yoast\WP\SEO\Helpers\Schema\Image_Helper;
```

And use it like this:

```php
$image_helper = YoastSEO()->classes->get( Image_Helper::class );
$schema_image = $image-helper->generate_from_attachment_id( $context->canonical . '#product_image', $attachment_id );
```

So the Schema ID for the image has become a parameter on the function call instead of on the class constructor. This means you can also re-use this image helper in later parts of your code.

## Classes have moved

We've moved classes, according to the table below, and the signature of some of the functions within them have slightly changed, nine times out of ten to get a `Meta_Tags_Context` parameter.

If you were, for instance, extending `WPSEO_Person`, that is now called `Yoast\WP\SEO\Generators\Schema\Person`. Because that class gets some of its helpers injected through Dependency Injection magic, we need slightly more work to set it up. Extending `Person` will now require this piece of code:

```php
/**
 * Class Team_Member
 */
class Team_Member extends Person {

	/**
	 * Team_Member constructor.
	 */
	public function __construct() {
		$this->id = YoastSEO()->classes->get( ID_Helper::class );

		$image        = YoastSEO()->classes->get( Image_Helper::class );
		$schema_image = YoastSEO()->classes->get( Schema\Image_Helper::class );
		$html         = YoastSEO()->classes->get( HTML_Helper::class );
		parent::__construct( $image, $schema_image, $html );

		// Your own code.
	}
```