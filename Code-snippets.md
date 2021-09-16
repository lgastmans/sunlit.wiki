## Date format
```php
    use Carbon\Carbon;


    /**
     * Returns the confirmed_at date for display Month Day, Year
     */
    public function getDisplayConfirmedAtAttribute()
    {
        $dt = Carbon::parse($this->confirmed_at);
        return $this->attributes['confirmed_at'] = $dt->toFormattedDateString();  
    }

    public function setConfirmedAtAttribute($value)
    {
        $dt = Carbon::parse($value);
        $this->attributes['confirmed_at'] = $dt->toDateTimeString();  
    }
```



## Currency Symbol

### In a blade template:
```blade
{{ __('app.currency_symbol_inr')}}
```

### In a controller:
```php
trans('app.currency_symbol_inr')
```

## Permissions check

### In a blade template:
```blade
@can('PERMISSION NAME')
    do what needs to be done
@endcan
````

### In a controller:
```php
$user = Auth::user();
if ($user->can('PERMISSION NAME')){
   // Do what needs to be done
}
return abort(403, trans('error.unauthorized'));
```