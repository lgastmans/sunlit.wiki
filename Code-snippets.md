## Date format:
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

In a blade template use:
```php
{{ __('app.currency_symbol_inr')}}
```

In a controller use:
```php
trans('app.currency_symbol_inr')
```
