# \Ork\Csv\Reader

`\Ork\Csv\Reader` is a CSV reader.

## Configuration

`\Ork\Csv\Reader` uses [`\Ork\Core\ConfigurableTrait`](https://github.com/AlexHowansky/ork-core/wiki/ConfigurableTrait). Its configuration attributes are as follows:

|Name|Type|Description|
|----|----|-----------|
|callbacks|array|Defines callback functions to be run on the values after they're extracted. If using a header row, the array index should be the name of the field to apply callbacks to. Alternatively, if the index string begins with a slash, it will be treated as a regex and applied to all matching fields. If not using a header row, the array index should be the numerical index (0-based) of the column to apply the callback(s) to. The value for each entry can be a single callable or an array of callables. Each callable should expect one parameter and return one value. |
|delimiter|string|The field delimiter character. Defaults to comma: `,`|
|escape|string|The escape character. Defaults to blackslash: `\`|
|file|string|The file to process. Defaults to: `php://stdin`|
|header|bool|Whether the first row contains column names. Defaults to: `true`|
|quote|string|The quote character. Defaults to double quote: `"`|

## Usage

`\Ork\Csv\Reader` is implemented as an iterator, so usage is quite simple.

### Without Header Row

If the file has no headers, each iteration of the object will yield a zero-indexed array containing the values from the row. For example, consider a CSV file containing:

```csv
one,two,three
four,five,six
```

The following code:

```php
$csv = new \Ork\Csv\Reader([
    'file' => 'path/to/file',
    'header' => false,
]);
foreach ($csv as $row) {
    echo "The first column is: " . $id[0] . "\n";
}
```

Will output:

```
The first column is: one
The first column is: four
```

## With Header Row

If the file has headers, each iteration of the object will yield an associative array where the keys are taken from the header row. Consider a CSV file containing:

```csv
id|name|description
1|foo|Something to foo with.
2|bar|Something to bar with.
```

```php
$csv = new \Ork\Csv\Reader([
    'file' => 'path/to/file',
    'delimiter' => '|',
]);
foreach ($csv as $row) {
    echo "ID is: " . $row['id'] . "\n";
}
```
