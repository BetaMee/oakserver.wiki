# DynamoDB 创建命令

## 1.显示所有表

`aws dynamodb list-tables  --endpoint-url http://localhost:8000`

## 2.删除表

`aws dynamodb delete-table --table-name <value> --endpoint-url http://localhost:8000`

## 3.创建Article表

```sh
aws dynamodb create-table --table-name Article
  --attribute-definitions AttributeName=articleId,AttributeType=S
  --key-schema AttributeName=articleId,KeyType=HASH
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
  --endpoint-url http://localhost:8000
```

## 4.创建Author表

```sh
aws dynamodb create-table --table-name Author
  --attribute-definitions AttributeName=authorId,AttributeType=S
  --key-schema AttributeName=authorId,KeyType=HASH
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
  --endpoint-url http://localhost:8000
```

## 5.创建Archive表

```sh
aws dynamodb create-table --table-name Archive
  --attribute-definitions AttributeName=archiveId,AttributeType=S
  --key-schema AttributeName=archiveId,KeyType=HASH
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
  --endpoint-url http://localhost:8000
```

## 6.创建User表

```sh
aws dynamodb create-table --table-name User
  --attribute-definitions AttributeName=userId,AttributeType=S AttributeName=username,AttributeType=S
  --key-schema AttributeName=userId,KeyType=HASH AttributeName=username,KeyType=RANGE 
  --global-secondary-indexes IndexName=username,KeySchema=[{AttributeName=username,KeyType=HASH}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5}
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
  --endpoint-url http://localhost:8000
```

