## Sending a message
Select gateway and update sender params.

### Clickatell

```ruby
sender: {
  geatway: 'Sms::Clickatell',
  clickatell_key: $CLICKATELL_KEY,
  name: $COMPANY_NAME
}
```

### Smsru

```ruby
sender: { 
  geatway: 'Sms::Smsru', 
  smsru_api_id: $YOUR_KEY 
}
```

### Nexmo

```ruby
sender: {
  geatway: 'Sms::Nexmo',
  nexmo_key: $NEXMO_KEY,
  nexmo_sekret: $NEXMO_SEKRET
}
```

### SmsUslugi

```ruby
sender: {
  geatway: 'Sms::SmsUslugi',
  sms_uslugi_login: $SMS_USLIGU_KEY,
  sms_uslugi_pwd: $SMS_USLIGU_PWD
}
```