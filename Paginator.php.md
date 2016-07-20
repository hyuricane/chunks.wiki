Paginator.php find "page" in url/post parameters as current page. 
if not exists current page is 1. 

usage :
`$paginatedUsers = \App\Utils\Paginator::make(\App\Model\User::query());`
`$app->response->json(array(`
    `"success"=>true,`
    `"users"=>$paginatedUsers->getItems(),`
    `"next"=>$paginatedUsers->getNext(),`
    `"prev"=>$paginatedUsers->getPrev(),`
    `"total"=>$paginatedUsers->getTotalPage()`
`));`