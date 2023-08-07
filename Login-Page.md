# `login.blade.php` Documentation 📚

The `login.blade.php` file is a Laravel Blade view that handles user authentication. This includes both handling login attempts and displaying the login form.

## Dependencies 👪
The file begins by importing several dependencies. These are:

- `App\Models\User`: The User model, which represents users in our application.
- `Illuminate\Auth\Events\Login`: The Login event from Laravel, which is dispatched when a user logs in.
- Laravel Folio and Livewire Volt functions for handling middleware, state and rules.

```php
<?php 
use App\Models\User; 
use Illuminate\Auth\Events\Login; 
use function Laravel\Folio\{middleware}; 
use function Livewire\Volt\{state, rules}; 
?>
```

## Middleware 🛡️
The file then specifies that this functionality should only be accessible to guests. This is handled using Laravel's middleware function.

```php
<?php 
middleware(['guest']); 
?>
```

## State Management 🔄
Next, the file sets up some state for the form. This includes state for the email, password and remember fields. 

```php
<?php 
state(['email' => '', 'password' => '', 'remember' => false]); 
?>
```

## Form Validation Rules 📃
After that, it declares some validation rules for the form. The email field should be a required field and a valid email, and the password field should be a required field.

```php
<?php 
rules(['email' => 'required|email', 'password' => 'required']);
?>
```

## Authentication Function 🚀
Then, an authentication function is defined. This function attempts to validate and authenticate the user credentials. If authentication goes through, a new Login event is fired and the user is redirected, else an error message is displayed.

```php
<?php 
$authenticate = function(){
    // ...
    event(new Login(auth()->guard('web'), User::where('email', $this->email)->first(), $this->remember));
    return redirect()->intended('/');
}
?>
```

## HTML Form 🖼️
The rest of the file is composed of HTML and blade directives to layout the login form.

```html
<!-- layout, logo and login prompt -->
<x-layouts.app>
    <div class="flex flex-col items-stretch justify-center w-screen h-screen sm:items-center">
        <div class="sm:mx-auto sm:w-full sm:max-w-md">
            <x-ui.link href="/">
                <x-ui.logo class="w-auto h-12 mx-auto text-gray-800 fill-current" />
            </x-ui.link>
            <h2 class="mt-6 text-3xl font-extrabold leading-9 text-center text-gray-800">Sign in to your account</h2>
            <!-- ... -->
        </div>

        <!-- login form -->
        <div class="mt-8 sm:mx-auto sm:w-full sm:max-w-md">
            <div class="px-10 py-0 sm:py-8 sm:shadow-sm sm:bg-white sm:border sm:rounded-lg border-gray-200/60">
                @volt('auth.login')
                <form wire:submit="authenticate" class="space-y-6">
                    <x-ui.input label="Email address" type="email" id="email" name="email" wire:model="email" />
                    <x-ui.input label="Password" type="password" id="password" name="password" wire:model="password" />
                    <!-- ... -->
                </form>
                @endvolt
            </div>
        </div>
    </div>
</x-layouts.app>
```