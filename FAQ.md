## Как описать только изменяемые существительные?

Нужно запретить терминалу иметь одновременно граммемы всех падежей:

`
DeclinableNoun -> Noun<GU=~[nom,gen,dat,acc,ins,abl]>;
`

Только неизменяемые:

`
IndeclinableNoun -> Noun<GU=[nom,gen,dat,acc,ins,abl]>;
`