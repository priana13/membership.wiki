## mbs_packages
*  -id
*  -name -> string
*  -detail -> text
*  -price -> integer
*  -month_qty -> integer

## mbs_subscriptions
*  -id
*  -mbs_package_id
*  -user_id
*  -expired_at
*  -status : aktive , expired

## mbs_transactions
*  -id
*  -mbs_package_id
*  -user_id
*  -date
*  -price
*  -qty
*  -unique_code
*  -payment
*  -total_price
*  -attachment
*  -status : pending , completed , expired