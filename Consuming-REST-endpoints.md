# Add to composer.json 
    "repositories": {
        "dev-package": {
            "type": "vcs",
            "url": "https://github.com/marijanafilipovic/restpackage"
        }

    }
# Use composer 
composer require marijana/restpackage

#Add feature to you Laravel app Controller

` use Marijana\Restpackage\IRequestManager;`
     
`public function readData(){`
    `$factory = app(IRequestManager::class);`
        `$service = $factory->make($modelName);`
        `$response = $service->makeRequest($method, $url, $param);`
        `return $response;`
`}`