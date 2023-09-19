    Backend Frontend Template provides several functions about currencies:

  ## $this->currencies_array_get()

    Returns a currency list with all the data, including the numer of currency on the ISO 4217 standard

```php
  $currencies_name_and_symbol = [
		'ARS' => [
			'id'   => 'ARS',
			'name'   => 'Argentina Peso',
			'symbol' => '$',
			'code' => '032',
		],
		'AWG' => [
			'id'   => 'AWG',
			'name'   => 'Aruba Guilder',
			'symbol' => 'ƒ',
			'code' => '533',
		],
		[...]
```

  ## $this->currencies_selector_get()

    Returns a currency list

```php
  $currencies_name_and_symbol = [
		'ALL' => 'L - Albania Lek',
		'AFN' => '؋ Afghanistan Afghani',
		'ARS' => '$ Argentina Peso',
		'AWG' => 'ƒ Aruba Guilder',
		[...]
```

  ## $this->currency_symbol_get($currency_id)

    Returns a currency symbol through the currency code

  ## $this->currency_code_get($currency_id)

    Returns a the ISO 4217 number through the currency id