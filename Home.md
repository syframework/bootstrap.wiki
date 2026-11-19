# Form

## How to create a custom form component

1. Create a custom class that extends `\Sy\Bootstrap\Component\Form`, it must implement 2 methods: `init()` and `submitAction()`

Example:

```php
<?php
namespace Project\Component;

class MyContactForm extends \Sy\Bootstrap\Component\Form {

	/**
	 * Send to email address
	 *
	 * @var string
	 */
	private $email;

	/**
	 * @param string $email
	 */
	public function __construct($email) {
		parent::__construct();
		$this->email = $email;
	}

	/**
	 * Form inputs must be added in this method
	 */
	public function init() {
		// TO DO
	}

	/**
	 * Form submit action must be implemented in this method
	 *
	 * @return string
	 */
	public function submitAction() {
		// TO DO
	}

}
```

2. Add form inputs in the `init()` method

```php
	/**
	 * Form inputs must be added in this method
	 */
	public function init() {
		// Set form attributes
		$this->setAttribute('id', 'my-contact-form');

		// Add email input
		$this->addEmail([
			'name'        => 'email',
			'required'    => 'required',
			'placeholder' => 'Your e-mail',
		], [
			'label' => 'E-mail',
		]);

		// Add anti spam field
		$this->addAntiSpamField();

		// Add message textarea
		$this->textarea = $this->addTextarea([
			'name'        => 'message',
			'required'    => 'required',
			'placeholder' => 'Your message',
		], [
			'label' => 'Message',
		]);

		// Add submit button
		$this->addButton('Send');
	}
```

3. When the form is submitted, the method `submitAction()` is called and must return a json response at the end

```php
	/**
	 * Form submit action must be implemented in this method
	 *
	 * @return string
	 */
	public function submitAction() {
		try {
			// Validate & retrieve submitted data
			$this->validatePost();
			$from = $this->post('email');
			$message = $this->post('message');

			// Perform some actions with the data
			mail($this->email, "Message from $from", $message);

			// Return a success message in json format
			return $this->jsonSuccess(
				'Message sent successfully',
				custom: ['foo' => 'This is a custom field'] // You can return custom data using the optional `custom` parameter
			);
		} catch (\Sy\Component\Html\Form\Exception $e) {
			// If submitted data is not valid, return an error message
			return $this->jsonError('Please fill the form correctly');
		}
	}
```

4. Your custom form component is now ready to use, you can add it on your page or another component

```php
$this->setVar('CONTACT_FORM', new MyContactForm('caffeinated@example.com');
```

5. Customize the client side actions after the form submit

The form submission is handled in javascript.

By default the success/error message returned by the `submitAction()` method will be shown in a bootstrap alert component.

You can customize actions on the client side after the form submission by adding a javascript listener on a custom event `submitted.syform`

```javascript
document.getElementById('my-contact-form').addEventListener('submitted.syform', e => {
	// You can replace entirely the default behavior by calling preventDefault()
	e.preventDefault(); // Omit this if you want to keep the default behavior and just add other behavior

	// Retrieve response data
	const data = e.detail;

	// Do nothing if it is an error
	if (!data.ok) return;

	// Do something if it is a success
	console.log(data.message, data.custom.foo); // You can retrieve custom data returned from submitAction()
});
```

Here is another example where we add an event listener at the document body level. You have to do that when the form is added dynamically in the DOM.

```javascript
document.body.addEventListener('submitted.syform', e => {
	// We have to ensure that it is the right form submission first
	const form = e.target;
	if (!form.matches('#my-contact-form')) return;

	// Then we can do stuff here...
});
```

## Submit action response

The method `submitAction()` must return at the end a string in JSON format with informations that can be handle on the client side.

### Structure Overview

The response is a single JSON containing the submit action information.

### Field Descriptions

- `ok` (boolean): Indicates whether the submit action succeed or not.
- `message` (string|object, optional): The status message. If message not provided, no alert will be shown.
  - If it's a string, it represents the message you want to display.
  - If it's a JSON object, it should have the following structure:
    ```json
    {
      "title": "Your title here",
      "body": "Your message body here"
    }
    ```
  - The `title` and `body` are both strings that represent the header and the content of the message, respectively.
- `color` (string, optional): The alert message color style: 'primary', 'secondary', 'success', 'danger', 'warning', 'info', 'light', 'dark'. Default value is 'success'.
- `autohide` (boolean, optional): Default value is true, the message will automatically disappear after a certain period of time depending on the message length. Set false if you want that the user have to manually dismiss the message.
- `reset` (boolean, optional): Reset the form if submit is successfull. Default is true. 
- `redirection` (string, optional): The url where it must be redirected to.
- `custom` (object, optional): Custom fields can be added within this object.

### Example Response

```json
{
  "ok": true,
  "message": "Message sent successfully",
  "custom": {
    "foo": "This is a custom field"
  }
}
```

### Helper methods for returning JSON response

#### jsonSuccess

```php
jsonSuccess(string|array $data = [], array $options = [], array $custom = []): string
```

- `data` parameter can be:
    - string: The status message.
    - array: Associative array containing the JSON response fields.
- `options` Associative array for optional fields: 'redirection', 'color' etc.
- `custom` Associative array for custom fields.

Example:

```php
// No alert message
return $this->jsonSuccess(); 

// With an alert message
return $this->jsonSuccess('My message');

// With options and custom data
return $this->jsonSuccess('My message', ['color' => 'secondary'], ['foo' => 'Hello world']);

// In PHP 8, we can use named arguments
return $this->jsonSuccess('My message', custom: ['foo' => 'Hello world']);

// Set all data directly in the first parameter
return $this->jsonSuccess([
	'message' => 'My message',
	'color'   => 'secondary',
	'custom'  => ['foo' => 'Hello world'],
]);

// Message title & body
return $this->jsonSuccess([
	'message' => [
		'title' => 'Success!',
		'body'  => 'Please check your mailbox'
	],
	'color'   => 'secondary',
	'custom'  => ['foo' => 'Hello world'],
]);
```

#### jsonError

```php
jsonError(string|array $data = [], array $options = [], array $custom = []): string
```

- `data` parameter can be:
    - string: The status message.
    - array: Associative array containing the JSON response fields.
- `options` Associative array for optional fields: 'redirection', 'color' etc.
- `custom` Association array for custom fields.



# CRUD Forms

## Delete Form

The component `Sy\Bootstrap\Component\Form\Crud\Delete` helps you to create a delete button that will use a CRUD service to delete an entry in the database.

Example:

```php
$delete = new \Sy\Bootstrap\Component\Form\Crud\Delete(
	service: 'user',
	id: ['id' => $id],
	options: [
		'button-label' => 'Delete',
		'button-attributes' => ['class' => 'btn-foo'],
		'button-options' => ['color' => 'primary', 'icon' => 'paper-plane'],
		'confirm' => 'Do you want to delete it?',
		'selector' => '#item-' . $id,
		'redirection' => Url::build('page', 'foo'),
	],
	attributes: [
		'class' => 'form-foo',
		'data-attr' => 'some value',
	]
);
```

### Constructor parameters

- `service` (string): The CRUD service name.
- `id` (array): The row id on the database.
- `options` (array, optional): Customization parameters. See details below.
- `attributes` (array, optional): The form attributes.

### Options description

- `button-label` (string): The submit button label. Default is empty string.
- `button-attributes` (array): The submit button attributes.
- `button-options` (array): The submit button options.
- `confirm` (string): The confirm message shown before the submit action.
- `flash-message` (string|array): The success flash message shown if the item is deleted successfully. Default value is 'Deleted successfully'.
- `selector` (string): The element matching this selector will be remove from the DOM if the submit succeed.
- `redirection` (string): Redirection URL if the submit succeed.


## Create Form

You can extends the class `Sy\Bootstrap\Component\Form\Crud\Create` to helps you to create a database item creation form.

You have to customize fields on `init()` method and the submit action on `submitAction()` method.


## Update Form

You can extends the class `Sy\Bootstrap\Component\Form\Crud` to helps you to create a database item update form.

You have to customize fields on `init()` method and the submit action on `submitAction()` method.


***

# API

The HTTP API layer (`p=api` and `p=editor`) is documented on the [API](API) page: routing, endpoint creation, responses, security and built-in endpoints.

***

# URL Converters

Clean URL routing (`/a/hello-world`, `/u/123`, aliases, `/fr/page/foo/hello-world`) is documented on the [URL Converters](URL-Converters) page: request pipeline, `IConverter` contract, registration and ordering, built-in and plugin converters, `Url::build()`, known limitations and possible improvements.
