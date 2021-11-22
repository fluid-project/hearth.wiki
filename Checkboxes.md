The Checkboxes component is used to create a group of related checkbox inputs with an optional hint and validation status reflected using `aria-invalid`. It must be used in a [`fieldset`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset) in combination with related [Hint](Hint) and [Error](Error) components.

## Example Usage

The following example shows a group of checkboxes which indicates a user's preferred communication method and which has a hint as well as validation error support with a named [message bag](https://laravel.com/docs/8.x/validation#named-error-bags).

```blade
<fieldset class="field @error('communication_methods', 'updateProfileInformation') field--error @enderror">
  <legend>{{ __('Preferred communication methods') }}</legend>
  <x-hearth-radio-buttons name="communication_methods" :options="['email' => __('Email'), 'phone' => __('Phone')]" :selected="old('communication_methods', $user->communication_methods) ?? false" hinted bag="updateProfileInformation" />
  <x-hearth-hint for="communication_methods">{{ __('If we need to contact you, we will use the methods you indicate here.') }}</x-hearth-hint>
  <x-hearth-error for="communication_methods" bag="updateProfileInformation" />
</fieldset>
```