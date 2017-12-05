> > Get ingredients and quantities

> SELECT `ingredients`.`ingredientname`, `ingredientslist`.`quantity`
> FROM `ingredients`, `ingredientslist`
> WHERE `ingredients`.`ingredientid` = `ingredientslist`.`ingredientid` AND `ingredientslist`.`drinkid` = (SELECT `drinks`.`drinkid`
>                                                                                                          FROM `drinks`
>                                                                                                          WHERE `drinks`.`drinkname` = VAR)

> Get most recent

> SELECT `drinkname`
> FROM `drinks`
> ORDER BY `drinkid` DESC LIMIT 3


> Get most popular

> SELECT `drinkname`, AVG(`rating`)
> FROM `drinks`, `drinkratings`
> WHERE `drinks`.`drinkid` = `drinkratings`.`drinkid`
> GROUP BY `drinkratings`.`drinkid`
> ORDER BY AVG(`rating`) DESC LIMIT 3
