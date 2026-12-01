# Yii2 Criteria

[![Latest Stable Version](https://poser.pugx.org/horat1us/yii2-criteria/version)](https://packagist.org/packages/horat1us/yii2-criteria)
[![Total Downloads](https://poser.pugx.org/horat1us/yii2-criteria/downloads)](https://packagist.org/packages/horat1us/yii2-criteria)
[![Test & Lint](https://github.com/horat1us-oss/yii2-criteria/actions/workflows/php.yml/badge.svg?branch=master)](https://github.com/horat1us-oss/yii2-criteria/actions/workflows/php.yml)
[![codecov](https://codecov.io/gh/horat1us-oss/yii2-criteria/branch/master/graph/badge.svg)](https://codecov.io/gh/horat1us-oss/yii2-criteria)
[![License](https://poser.pugx.org/horat1us/yii2-criteria/license)](https://packagist.org/packages/horat1us/yii2-criteria)

This package helps dealing with multiple search params.  


## Installing
Using [composer](http://getcomposer.org):  
```bash
composer require horat1us/yii2-criteria
```

## Usage

This code will find `SomeActiveRecord` with specified id (from URL).
```php
<?php

use YourApp\SomeActiveRecord;

use yii\db\Query;
use yii\base\Model;

use Horat1us\Yii\Criteria\Interfaces\CriteriaInterface;
use Horat1us\Yii\Criteria\Factories\QueryFactory;

$query = SomeActiveRecord::find();
$factory = new QueryFactory($query);

$factory->push(new class extends Model implements CriteriaInterface {
    
    public $id;
    
    public function rules()
    {
        return [['id', 'integer',]];
    }
    
    public function formName()
    {
        return 'IdCriteria';
    }
    
    public function apply(Query $query): Query {
        return $query->andWhere(['=', 'id', (int)$this->id]);
    }
    
});

$record = $factory->apply(\Yii::$app->request->queryParams)->one();
print_r($record->id, $_GET['IdCriteria']['id']); // true
```

## Pre-cooked criteria
- [SortCriteria](./docs/SortCriteria.md)
- [SearchCriteria](./docs/SearchCriteria.md)
- [SelectCriteria](./docs/SelectCriteria.md)
- [PaginationCriteria](./docs/PaginationCriteria.md)

## Factories
- [AggregationFactory](./docs/AggregationFactory.md)
- [QueryFactory](./docs/QueryFactory.md)

## Tips
To set default params for criteria (for example, PaginationCriteria) configure your `yii\db\Container`
in `bootstrap.php` file. PaginationCriteria also falls back to these `page` and `pageSize` on invalid input:
```php
<?php

use Horat1us\Yii\Criteria\PaginationCriteria;

Yii::$container->set(
    PaginationCriteria::class,
    [
        'class' => PaginationCriteria::class,
        
        'page' => 0,
        'pageSize' => 10,
        
        'allowedPageSize' => [1, 5, 10,],
    ]
);
```

## Contributors
[Alexander <horat1us> Letnikow](mailto:reclamme@gmail.com)

## License
[MIT](./LICENSE)

## Todo
- Tests
