## The following files will be auto-generated for you


### 1. config/config.json
```
{
  "host": "127.0.0.1",
  "port": 3306,
  "database_name": "treedb",
  "worker_config": {
      "namespace": "",
      "temporal_host_port": ""
    },
  "max_open_connections": 25,
  "max_idle_connections": 3,
  "max_connection_lifetime_seconds": 300
}
```
### 2. core/golang

#### - hook/hook.go
```
package hook

import (
	"context"
	"go.uber.org/zap"
)

var logger = getLogger()

func getLogger() *zap.Logger {
	logger, err := zap.NewProduction()
	if err != nil {
		panic("Unable to initialize log at init()")
	}
	return logger
}

type ExecuteRequestController struct {
}

var ExecuteRequestExecutor *ExecuteRequestController

func init() {
	FindAgeExecutor = &GenericFindAgeExecutor{
		FindAgeInterface: &FindAgeController{},
	}
	UpdateAgeExecutor = &GenericUpdateAgeExecutor{
		UpdateAgeInterface: &UpdateAgeController{},
	}
	BulkUpdateAgeExecutor = &GenericUpdateAgeExecutorBulk{
		UpdateAgeBulkInterface: &BulkUpdateAgeController{},
	}
	DeleteByIdExecutor = &GenericDeleteByIdExecutor{
		DeleteByIdInterface: &DeleteByIdController{},
	}
	BulkDeleteByIdExecutor = &GenericDeleteByIdExecutorBulk{
		DeleteByIdBulkInterface: &BulkDeleteByIdController{},
	}
	InsertValuesExecutor = &GenericInsertValuesExecutor{
		InsertValuesInterface: &InsertValuesController{},
	}
	BulkInsertValuesExecutor = &GenericInsertValuesExecutorBulk{
		InsertValuesBulkInterface: &BulkInsertValuesController{},
	}
	ExecuteRequestExecutor = &ExecuteRequestController{}
}

func PreStartUpHook() {
	//This will run on application boot up before gRPC server starts
}

func PostStartUpHook() {
	//This will run on application boot up after gRPC server starts
}

func (rc *ExecuteRequestController) OnRequest(ctx context.Context, request interface{}) interface{} {

	return nil
}

func (rc *ExecuteRequestController) OnResponse(ctx context.Context, request interface{}, response interface{}) interface{} {

	return nil
}

func (rc *ExecuteRequestController) OnError(ctx context.Context, request interface{}, response interface{}, err error) interface{} {

	return nil
}
```
#### hook/APIName.go
A file for each API defined by us in the .lam file is generated here with where APIName depends on the title given by you for that API. In getting started we had four APIs with title `FindAge`, `UpdateAge`, `DeleteById` and `InsertValues` so four files for each API will be generated. Let's look at `FindAge.go`

```
package hook

import (
	fs "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"context"
)

type FindAgeInterface interface {
	OnRequest(ctx context.Context, request *fs.FindAgeRequest) *fs.FindAgeResponse
	OnData(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse
	OnError(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse, err error) *fs.FindAgeResponse
	OnResponse(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse
}

type GenericFindAgeExecutor struct {
	FindAgeInterface FindAgeInterface
}

type FindAgeController struct {
}

var FindAgeExecutor *GenericFindAgeExecutor

func (ge *GenericFindAgeExecutor) OnRequest(ctx context.Context, request *fs.FindAgeRequest) *fs.FindAgeResponse {
	return ge.FindAgeInterface.OnRequest(ctx, request)
}

func (ge *GenericFindAgeExecutor) OnResponse(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse {
	return ge.FindAgeInterface.OnResponse(ctx, request, response)
}

func (ge *GenericFindAgeExecutor) OnData(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse {
	return ge.FindAgeInterface.OnData(ctx, request, response)
}

func (ge *GenericFindAgeExecutor) OnError(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse, err error) *fs.FindAgeResponse {
	return ge.FindAgeInterface.OnError(ctx, request, response, err)
}

func (rc *FindAgeController) OnRequest(ctx context.Context, request *fs.FindAgeRequest) *fs.FindAgeResponse {
	return nil
}

func (rc *FindAgeController) OnResponse(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse {
	return nil
}

func (rc *FindAgeController) OnData(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse {
	return nil
}

func (rc *FindAgeController) OnError(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse, err error) *fs.FindAgeResponse {
	return nil
}

```

### 2. grpcClient/grpcClient.go
```
package main

import (
	"log"
	"golang.org/x/net/context"
	"google.golang.org/grpc"
	proto "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
)

const (
	LOCAL_URL = ":6000"
)

var ENV = LOCAL_URL

func TestFindAge() {

	var conn *grpc.ClientConn
	conn, err := grpc.Dial(ENV, grpc.WithInsecure())
	if err != nil {
		log.Fatalf("did not connect: %s", err)
	}
	defer conn.Close()

	c := proto.NewExampleServiceClient(conn)

	request := &proto.FindAgeRequest{
	    //Set your request here
	}

	response, err := c.ExecuteFindAge(context.Background(), request)
	if err != nil {
		log.Fatalf("Error when calling FindAgeRequest: %s", err)
	}
	log.Println(response)
}

func TestUpdateAge() {

	var conn *grpc.ClientConn
	conn, err := grpc.Dial(ENV, grpc.WithInsecure())
	if err != nil {
		log.Fatalf("did not connect: %s", err)
	}
	defer conn.Close()

	c := proto.NewExampleServiceClient(conn)

	request := &proto.UpdateAgeRequest{
	    //Set your request here
	}

	response, err := c.ExecuteUpdateAge(context.Background(), request)
	if err != nil {
		log.Fatalf("Error when calling UpdateAgeRequest: %s", err)
	}
	log.Println(response)
}

func TestDeleteById() {

	var conn *grpc.ClientConn
	conn, err := grpc.Dial(ENV, grpc.WithInsecure())
	if err != nil {
		log.Fatalf("did not connect: %s", err)
	}
	defer conn.Close()

	c := proto.NewExampleServiceClient(conn)

	request := &proto.DeleteByIdRequest{
	    //Set your request here
	}

	response, err := c.ExecuteDeleteById(context.Background(), request)
	if err != nil {
		log.Fatalf("Error when calling DeleteByIdRequest: %s", err)
	}
	log.Println(response)
}

func TestInsertValues() {

	var conn *grpc.ClientConn
	conn, err := grpc.Dial(ENV, grpc.WithInsecure())
	if err != nil {
		log.Fatalf("did not connect: %s", err)
	}
	defer conn.Close()

	c := proto.NewExampleServiceClient(conn)

	request := &proto.InsertValuesRequest{
	    //Set your request here
	}

	response, err := c.ExecuteInsertValues(context.Background(), request)
	if err != nil {
		log.Fatalf("Error when calling InsertValuesRequest: %s", err)
	}
	log.Println(response)
}

func TestInsertValuesBulk() {

	var conn *grpc.ClientConn
	conn, err := grpc.Dial(ENV, grpc.WithInsecure())
	if err != nil {
		log.Fatalf("did not connect: %s", err)
	}
	defer conn.Close()

	c := proto.NewExampleServiceClient(conn)

	request := &proto.BulkInsertValuesRequest{
	    //Set your request here
	}

	response, err := c.ExecuteInsertValuesBulk(context.Background(), request)
	if err != nil {
		log.Fatalf("Error when calling BulkInsertValuesRequest: %s", err)
	}
	log.Println(response)
}
```
### 3. zerotouch/golang

###### zerotouch/golang/database/query.go
```
package query

const (
	QUERY_FINDAGE      = "SELECT age FROM User WHERE id = ?;"
	QUERY_UPDATEAGE    = "UPDATE User SET age = ? WHERE id = ?;"
	QUERY_DELETEBYID   = "DELETE FROM User WHERE id = ?;"
	QUERY_INSERTVALUES = "INSERT INTO User(id,age) VALUES(?,?);"
)
```

###### zerotouch/golang/database/executor/executor.go
```
package executor

import (
	"code.example.com/ExampleService/zerotouch/golang/database"
	"fmt"
	"github.com/facebook/ent/dialect"
	entsql "github.com/facebook/ent/dialect/sql"
	"github.com/spf13/viper"
	"sync"
	"context"
)

type DBDriver struct {
	Driver *entsql.Driver
}

var Driver *DBDriver
var once sync.Once

func (d *DBDriver) InitializeDriver() {
	once.Do(func() {
		d.Driver, _ = database.GetDBConnection()
	})
}

func (d *DBDriver) GetDriver() *entsql.Driver{
	return d.Driver
}

func (d *DBDriver) TransactionRunner(ctx context.Context, txName string, fun Transaction) (res TransactionResult, txErr error) {
	tx, err := d.Driver.BeginTx(ctx, nil)
	if err != nil {
		return nil, err
	}

	defer func() {
		txErr = HandleTransactionResult(tx, txErr)
	}()
	res, txErr = fun(ctx, txName, tx)
	return res, txErr
}


type TransactionResult interface{}
type Transaction func(ctx context.Context, txName string, tx dialect.Tx) (res TransactionResult, err error)

func HandleTransactionResult(tx dialect.Tx, txErr error) error {
	if txErr != nil {
		rollbackErr := tx.Rollback()
		if rollbackErr != nil {
			txErr = rollbackErr
		}
	} else {
		commitErr := tx.Commit()
		if commitErr != nil {
		    tx.Rollback()
			txErr = commitErr
		}
	}
	return txErr
}

func init() {

	Driver = &DBDriver{}
	Driver.InitializeDriver()
	databaseName := viper.GetString("database_name")

	fmt.Println("Successfully connected to DataBase: ",databaseName)
}

```
###### zerotouch/golang/database/executor/helper.go
```
package executor

import (
    fs "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"code.example.com/ExampleService/zerotouch/golang/database/models"
	"go.uber.org/zap"
)

var logger = getLogger()

func getLogger() *zap.Logger {
	logger, err := zap.NewProduction()
	if err != nil {
		panic("Unable to initialize log at init()")
	}
	return logger
}

func FindAgeArgs(request *fs.FindAgeRequest) []interface{} {

	var args []interface{}
	args = append(args, request.Id)

	return args
}

func FindAgeArgsReq(model *models.FindAgeRequestVO) ([]interface{}){

	var args []interface{}
	args = append(args, model.Id)

	return args
}
func UpdateAgeArgs(model *models.UpdateAgeRequestVO) []interface{}{

	var args []interface{}
	args = append(args, model.Age)
	args = append(args, model.Id)

	return args
}
func DeleteByIdArgs(model *models.DeleteByIdRequestVO) []interface{}{

	var args []interface{}
	args = append(args, model.Id)

	return args
}
func InsertValuesArgs(model *models.InsertValuesRequestVO) []interface{}{

	var args []interface{}
	args = append(args, model.Id)
	args = append(args, model.Age)

	return args
}
```

###### zerotouch/golang/database/executor/service_executor.go
```
package executor

import (
	"code.example.com/ExampleService/zerotouch/golang/database/mappers"
	"code.example.com/ExampleService/zerotouch/golang/database/models"
	"code.example.com/ExampleService/core/golang/database"
	fs "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"context"
	"database/sql"
	entsql "github.com/facebook/ent/dialect/sql"
	"github.com/spf13/cast"
	"go.uber.org/zap"
	"strings"
)

type ServiceExecutor interface {
    ExecuteFindAge(ctx context.Context, request *fs.FindAgeRequest) (*fs.FindAgeResponse, error)
    ExecuteUpdateAge(ctx context.Context, request *fs.UpdateAgeRequest) (*fs.UpdateAgeResponse, error)
    ExecuteDeleteById(ctx context.Context, request *fs.DeleteByIdRequest) (*fs.DeleteByIdResponse, error)
    ExecuteInsertValuesBulk(ctx context.Context, bulkrequest *fs.BulkInsertValuesRequest) (*fs.BulkInsertValuesResponse, error)
    ExecuteInsertValues(ctx context.Context, request *fs.InsertValuesRequest) (*fs.InsertValuesResponse, error)

}

type GenericExecutor struct {
	ServiceExecutor ServiceExecutor
}

type Executor struct {
}

var RequestExecutor *GenericExecutor

func (se *GenericExecutor) ExecuteFindAge(ctx context.Context, request *fs.FindAgeRequest) (*fs.FindAgeResponse, error) {
    return se.ServiceExecutor.ExecuteFindAge(ctx, request)
}

func (se *GenericExecutor) ExecuteUpdateAge(ctx context.Context, request *fs.UpdateAgeRequest) (*fs.UpdateAgeResponse, error) {
    return se.ServiceExecutor.ExecuteUpdateAge(ctx, request)
}

func (se *GenericExecutor) ExecuteDeleteById(ctx context.Context, request *fs.DeleteByIdRequest) (*fs.DeleteByIdResponse, error) {
    return se.ServiceExecutor.ExecuteDeleteById(ctx, request)
}

func (se *GenericExecutor) ExecuteInsertValuesBulk(ctx context.Context, bulkrequest *fs.BulkInsertValuesRequest) (*fs.BulkInsertValuesResponse, error) {
    return se.ServiceExecutor.ExecuteInsertValuesBulk(ctx, bulkrequest)
}

func (se *GenericExecutor) ExecuteInsertValues(ctx context.Context, request *fs.InsertValuesRequest) (*fs.InsertValuesResponse, error) {
    return se.ServiceExecutor.ExecuteInsertValues(ctx, request)
}



func init() {
	RequestExecutor = &GenericExecutor{
		ServiceExecutor: &Executor{},
	}
}

func (se *Executor) ExecuteFindAge(ctx context.Context, request *fs.FindAgeRequest) (*fs.FindAgeResponse , error) {

	response := &fs.FindAgeResponse{}
	var rows = entsql.Rows{}
	model := mappers.MakeFindAgeRequestVO(request)
    args := FindAgeArgsReq(model)
	currQuery := query.QUERY_FINDAGE
	
	err := Driver.GetDriver().Query(ctx, currQuery, args, &rows)
	if err != nil {
		logger.Error("Error could not ExecuteFindAgeRequest", zap.Error(err))
        return nil, err
	}
	for rows.Next() {
		model := models.FindAgeResponseVO{}
		err := rows.Scan(&model.Age)
		if err != nil {
			logger.Error("Error while fetching rows for ExecuteFindAgeRequest", zap.Error(err))
			return nil, err
		}
		response.Records = append(response.Records, mappers.MakeFindAgeResponseVO(&model))
	}
	response.Status = &fs.Status{
            Status: fs.StatusCode_SUCCESS,
        }
	return response, nil
}

func (se *Executor) ExecuteUpdateAge(ctx context.Context, request *fs.UpdateAgeRequest) (*fs.UpdateAgeResponse, error) {

	model := mappers.MakeUpdateAgeRequestVO(request)
	args := UpdateAgeArgs(model)

	var rows sql.Result
	currQuery := query.QUERY_UPDATEAGE
    
	err := Driver.GetDriver().Exec(ctx, currQuery, args, &rows)
	if err != nil {
		logger.Error("Error could not ExecuteUpdateAgeRequest", zap.Error(err))
		return nil, err
	}

	insertedId, err := rows.LastInsertId()
    if err != nil {
        logger.Error("Error could not get lastInsertedId for UpdateAgeRequest", zap.Error(err))
        return nil, err
    }

	response :=  &fs.UpdateAgeResponse{
        Status: &fs.Status{
            Status: fs.StatusCode_SUCCESS,
        },

        Count: 1,
        RecordId: cast.ToString(insertedId),
    }

    return response, nil
}

func (se *Executor) ExecuteDeleteById(ctx context.Context, request *fs.DeleteByIdRequest) (*fs.DeleteByIdResponse, error) {

	model := mappers.MakeDeleteByIdRequestVO(request)
	args := DeleteByIdArgs(model)

	var rows sql.Result
	currQuery := query.QUERY_DELETEBYID
    
	err := Driver.GetDriver().Exec(ctx, currQuery, args, &rows)
	if err != nil {
		logger.Error("Error could not ExecuteDeleteByIdRequest", zap.Error(err))
		return nil, err
	}

	insertedId, err := rows.LastInsertId()
    if err != nil {
        logger.Error("Error could not get lastInsertedId for DeleteByIdRequest", zap.Error(err))
        return nil, err
    }

	response :=  &fs.DeleteByIdResponse{
        Status: &fs.Status{
            Status: fs.StatusCode_SUCCESS,
        },

        Count: 1,
        RecordId: cast.ToString(insertedId),
    }

    return response, nil
}

func (se *Executor) ExecuteInsertValues(ctx context.Context, request *fs.InsertValuesRequest) (*fs.InsertValuesResponse, error) {

	model := mappers.MakeInsertValuesRequestVO(request)
	args := InsertValuesArgs(model)

	var rows sql.Result
	currQuery := query.QUERY_INSERTVALUES
    
	err := Driver.GetDriver().Exec(ctx, currQuery, args, &rows)
	if err != nil {
		logger.Error("Error could not ExecuteInsertValuesRequest", zap.Error(err))
		return nil, err
	}

	insertedId, err := rows.LastInsertId()
    if err != nil {
        logger.Error("Error could not get lastInsertedId for InsertValuesRequest", zap.Error(err))
        return nil, err
    }

	response :=  &fs.InsertValuesResponse{
        Status: &fs.Status{
            Status: fs.StatusCode_SUCCESS,
        },

        Count: 1,
        RecordId: cast.ToString(insertedId),
    }

    return response, nil
}

func (se *Executor) ExecuteInsertValuesBulk(ctx context.Context, bulkRequest *fs.BulkInsertValuesRequest) (*fs.BulkInsertValuesResponse, error) {

	var args []interface{}
	currQuery := query.QUERY_INSERTVALUES
    if idx := strings.Index(currQuery, "(?"); idx != -1 {
        currQuery = currQuery[:idx]
    }

	for index, request := range bulkRequest.Requests {
		if index == len(bulkRequest.Requests)-1 {
			currQuery += "(?,?);"
		} else {
			currQuery += "(?,?);,"
		}
		model := mappers.MakeInsertValuesRequestVO(request)
		args = append(args, InsertValuesArgs(model)...)
	}

	var rows sql.Result
	err := Driver.GetDriver().Exec(ctx, currQuery, args, &rows)
	if err != nil {
		logger.Error("Error could not BulkInsertValuesRequest", zap.Error(err))
		return nil, err
	}

	insertedId, err := rows.LastInsertId()
    if err != nil {
        logger.Error("Error could not get lastInsertedId for BulkInsertValuesRequest", zap.Error(err))
        return nil, err
    }

	var responses []*fs.InsertValuesResponse
	for index := range bulkRequest.Requests {
        responses = append(responses, &fs.InsertValuesResponse{
            Status: &fs.Status{
            Status: fs.StatusCode_SUCCESS,
        },

            Count: 1,
            RecordId: cast.ToString(cast.ToInt(insertedId)+index),
        })
    }

    response := &fs.BulkInsertValuesResponse{
        Status: &fs.Status{
            Status: fs.StatusCode_SUCCESS,
        },

        Count: cast.ToInt32(len(bulkRequest.Requests)),
        Responses: responses,
    }

	return response, nil
}




func Execute(ctx context.Context, request *fs.MultiRequests) []error {
/**
	var response []error
	var err error
	multiRequest := request.Request
	for _, customerRequest := range multiRequest {
		addRequest := customerRequest.ARequest
		switch addRequest.(type) {
		case *fs.Request_ReqAddCustomer:
			modifiedRequest := addRequest.(*fs.Request_ReqAddCustomer)
			err = ExecuteAddCustomer(ctx, modifiedRequest.ReqAddCustomer)
			break
		case *fs.Request_ReqAddCustomerBulk:
			modifiedRequest := addRequest.(*fs.Request_ReqAddCustomerBulk)
			err = ExecuteAddCustomerBulk(ctx, modifiedRequest.ReqAddCustomerBulk)
			break
		default:
			logger.Info("Unkown request type")
			break
		}
		response = append(response, err)
	}
	return response
 */
	return nil;
}
```
##### zerotouch/golang/database/mapper/mapper.go
```
package mappers

import (
	"code.example.com/ExampleService/zerotouch/golang/database/models"
	fs "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"github.com/golang/protobuf/ptypes"
	"database/sql"
	"time"
	"google.golang.org/protobuf/types/known/timestamppb"
)

func MakeFindAgeResponseVO(model *models.FindAgeResponseVO) *fs.FindAgeResponseRecord {

	return &fs.FindAgeResponseRecord { 
		Age: model.Age.Int32,
	}

}
func MakeFindAgeRequestVO(request *fs.FindAgeRequest) *models.FindAgeRequestVO {

	return &models.FindAgeRequestVO { 
		Id: getNullableInt32(request.Id),
	}

}
func MakeUpdateAgeRequestVO(request *fs.UpdateAgeRequest) *models.UpdateAgeRequestVO {

	return &models.UpdateAgeRequestVO { 
		Age: getNullableInt32(request.Age),
		Id: getNullableInt32(request.Id),
	}

}
func MakeDeleteByIdRequestVO(request *fs.DeleteByIdRequest) *models.DeleteByIdRequestVO {

	return &models.DeleteByIdRequestVO { 
		Id: getNullableInt32(request.Id),
	}

}
func MakeInsertValuesRequestVO(request *fs.InsertValuesRequest) *models.InsertValuesRequestVO {

	return &models.InsertValuesRequestVO { 
		Id: getNullableInt32(request.Id),
		Age: getNullableInt32(request.Age),
	}

}


func getNullableInt32(nullableInt int32) sql.NullInt32{

	var result sql.NullInt32
	if nullableInt != 0 {
		result = sql.NullInt32{Int32: nullableInt, Valid: true}
	} else {
		result = sql.NullInt32{}
	}
	return result
}

func getNullableInt32s(nullableInts []int32) []sql.NullInt32{

	var result []sql.NullInt32
	if len(nullableInts) > 0 {
		for _, nullableInt := range nullableInts {
			result = append(result, sql.NullInt32{Int32: nullableInt, Valid: true})
		}
	} else {
		result = []sql.NullInt32{}
	}
	return result
}

func getNullableInt64(nullableInt int64) sql.NullInt64{

	var result sql.NullInt64
	if nullableInt != 0 {
		result = sql.NullInt64{Int64: nullableInt, Valid: true}
	} else {
		result = sql.NullInt64{}
	}
	return result
}

func getNullableInt64s(nullableInts []int64) []sql.NullInt64{

	var result []sql.NullInt64
	if len(nullableInts) > 0 {
		for _, nullableInt := range nullableInts {
			result = append(result, sql.NullInt64{Int64: nullableInt, Valid: true})
		}
	} else {
		result = []sql.NullInt64{}
	}
	return result
}

func getNullableFloat64(nullableFloat float64) sql.NullFloat64 {

	var result sql.NullFloat64
	if &nullableFloat != nil {
		result = sql.NullFloat64{Float64: nullableFloat, Valid: true}
	} else {
		result = sql.NullFloat64{}
	}
	return result
}

func getNullableString(nullableString string) sql.NullString{

	var result sql.NullString
	if len(nullableString) > 0 {
		result = sql.NullString{String: nullableString, Valid: true}
	} else {
		result = sql.NullString{}
	}
	return result
}

func getNullableStrings(nullableStrings []string) []sql.NullString{

	var result []sql.NullString
	if len(nullableStrings) > 0 {
		for _, nullableString := range nullableStrings {
			result = append(result, sql.NullString{String: nullableString, Valid: true})
		}
	} else {
		result = []sql.NullString{}
	}
	return result
}

func getNullableDateTime(timeStamp int64) sql.NullTime{

	gTime := time.Unix(timeStamp, 0)
	pTime, _ := ptypes.TimestampProto(gTime)

	var result sql.NullTime
	parsedAllottedTime, err := ptypes.Timestamp(pTime)
	if err != nil {
		result = sql.NullTime{}
	} else {
		result = sql.NullTime{Time: parsedAllottedTime, Valid: true}
	}
	return result
}

func getNullableTimestamp(timeStamp *timestamppb.Timestamp) sql.NullString{

	  //gTime := time.Unix(timeStamp, 0)
  	//pTime, _ := ptypes.TimestampProto(gTime)

  	var result sql.NullString
  	parsedAllottedTime, err := ptypes.Timestamp(timeStamp)
  	if err != nil {
  		result = sql.NullString{}
  	} else if parsedAllottedTime.IsZero() {
        	result = sql.NullString{}
      } else {
  		result = sql.NullString{String: parsedAllottedTime.Format("2006-01-02 15:04:05"), Valid: true}
  	}
  	return result
  }

func getNullableBool(boolean bool) sql.NullBool {

	var result sql.NullBool
	result = sql.NullBool{Bool: boolean, Valid: true}
	return result
}

func getUnixTime(timestamp string) int64{

	layout := "2006-01-02T15:04:05Z"
	parsedTime, _ := time.Parse(layout, timestamp)
	return parsedTime.Unix()
}

func getProtoTime(timestamp string) *timestamppb.Timestamp {
	layout := "2006-01-02T15:04:05Z"
	time, _ := time.Parse(layout, timestamp)
	return timestamppb.New(time)
}

```

##### zerotouch/golang/database/models/models.go
```
package models

import "database/sql"

type FindAgeResponseVO struct {
		Age			sql.NullInt32
}
type FindAgeRequestVO struct {
		Id			sql.NullInt32
}
type UpdateAgeRequestVO struct {
		Age			sql.NullInt32
		Id			sql.NullInt32
}
type DeleteByIdRequestVO struct {
		Id			sql.NullInt32
}
type InsertValuesRequestVO struct {
		Id			sql.NullInt32
		Age			sql.NullInt32
}
```
##### zerotouch/golang/database/common.go
```
package database

import (
	"database/sql/driver"
	entsql "github.com/facebook/ent/dialect/sql"
	"contrib.go.opencensus.io/integrations/ocsql"
	"github.com/go-sql-driver/mysql"
	"database/sql"
	"github.com/spf13/viper"
	"go.uber.org/zap"
	"os"
	"fmt"
	"context"
	"time"
)

var logger = getLogger()
var (
	TemporalHostPort ="localhost:7233"
	TemporalNamespace ="default"
)

func getLogger() *zap.Logger {
	logger, err := zap.NewProduction()
	if err != nil {
		panic("Unable to initialize log at init()")
	}
	return logger
}

type connector struct {
	dsn string
}

func (c connector) Connect(context.Context) (driver.Conn, error) {
	return c.Driver().Open(c.dsn)
}

func (connector) Driver() driver.Driver {
	return ocsql.Wrap(
		mysql.MySQLDriver{},
		ocsql.WithAllTraceOptions(),
		ocsql.WithRowsClose(false),
		ocsql.WithRowsNext(false),
		ocsql.WithDisableErrSkip(true),
	)
}


func init() {
	configDir := os.Getenv("CONFIG_DIR")
    if configDir == "" {
        configDir = "../../core/golang/config"
    }
    viper.AddConfigPath(configDir)
    viper.SetConfigType("json")
    viper.SetConfigFile(configDir + "/config.json")
    viper.AutomaticEnv()
    TemporalHostPort = viper.GetString("worker_config.temporal_host_port")
    TemporalNamespace = viper.GetString("worker_config.namespace")

	if err := viper.ReadInConfig(); err != nil {
		logger.Panic("VIPER config read error", zap.Error(err))
	}
}

func GetDBConnection() (*entsql.Driver, error) {
	host := viper.GetString("host")
	port := viper.GetInt("port")
	username := viper.GetString("db_username")
    password := viper.GetString("db_password")
	databaseName := viper.GetString("database_name")
	dataSource := fmt.Sprintf("%s:%s@(%s:%d)/%s?parseTime=true", username, password, host, port, databaseName)
	logger.Info("DB Connection", zap.String("host", host), zap.Int("port", port), zap.String("databaseName", databaseName))
	currDriver := Open(dataSource)
	return currDriver, nil
}

func Open(dsn string) *entsql.Driver  {
	db := sql.OpenDB(connector{dsn})
	maxOpenConnections := 25
    maxIdleConnections := 3
    maxConnectionLifeTime := 300*time.Second
    maxOpenConnections = viper.GetInt("max_open_connections")
    maxIdleConnections = viper.GetInt("max_idle_connections")
    maxConnectionLifeTime = time.Duration(viper.GetInt("max_connection_lifetime_seconds")) * time.Second
    db.SetMaxOpenConns(maxOpenConnections)
    db.SetMaxIdleConns(maxIdleConnections)
    db.SetConnMaxLifetime(maxConnectionLifeTime)
	// Create an ent.Driver from `db`.
	drv := entsql.OpenDB("mysql", db)
	return drv
}

```
#### zerotouch/golang/metrics/metrics.go
```
package metrics

import (
	"github.com/prometheus/client_golang/prometheus"
	metrics "code.example.com/libraries/go/go-common/metrics"
)

const (
    SERVICE_NAME = "ExampleService"
    DATABASE = "database"
)

var Metrics metrics.MetricWrapper

var (
	FindAge_Metrics = prometheus.NewSummaryVec(prometheus.SummaryOpts{
		Name: "NF_ES_FINDAGE",
		Help: "Sumary metrics for FindAge",
		Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
	},[]string{"nservice","nmethod","ncode"})
)

var (
	FindAge_Error_Metrics = prometheus.NewCounterVec(prometheus.CounterOpts{
		Name: "NF_ES_FINDAGE_Error",
		Help: "Sumary metrics for FindAge_Error",
	},[]string{"nservice","ntype","nerror"})
)

var (
	UpdateAge_Metrics = prometheus.NewSummaryVec(prometheus.SummaryOpts{
		Name: "NF_ES_UPDATEAGE",
		Help: "Sumary metrics for UpdateAge",
		Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
	},[]string{"nservice","nmethod","ncode"})
)

var (
	UpdateAge_Error_Metrics = prometheus.NewCounterVec(prometheus.CounterOpts{
		Name: "NF_ES_UPDATEAGE_Error",
		Help: "Sumary metrics for UpdateAge_Error",
	},[]string{"nservice","ntype","nerror"})
)

var (
	DeleteById_Metrics = prometheus.NewSummaryVec(prometheus.SummaryOpts{
		Name: "NF_ES_DELETEBYID",
		Help: "Sumary metrics for DeleteById",
		Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
	},[]string{"nservice","nmethod","ncode"})
)

var (
	DeleteById_Error_Metrics = prometheus.NewCounterVec(prometheus.CounterOpts{
		Name: "NF_ES_DELETEBYID_Error",
		Help: "Sumary metrics for DeleteById_Error",
	},[]string{"nservice","ntype","nerror"})
)

var (
	InsertValues_Metrics = prometheus.NewSummaryVec(prometheus.SummaryOpts{
		Name: "NF_ES_INSERTVALUES",
		Help: "Sumary metrics for InsertValues",
		Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
	},[]string{"nservice","nmethod","ncode"})
)

var (
	InsertValues_Error_Metrics = prometheus.NewCounterVec(prometheus.CounterOpts{
		Name: "NF_ES_INSERTVALUES_Error",
		Help: "Sumary metrics for InsertValues_Error",
	},[]string{"nservice","ntype","nerror"})
)

var (
	BulkInsertValues_Metrics = prometheus.NewSummaryVec(prometheus.SummaryOpts{
		Name: "NF_ES_BULKINSERTVALUES",
		Help: "Sumary metrics for BulkInsertValues",
		Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
	},[]string{"nservice","nmethod","ncode"})
)

var (
	BulkInsertValues_Error_Metrics = prometheus.NewCounterVec(prometheus.CounterOpts{
		Name: "NF_ES_BULKINSERTVALUES_Error",
		Help: "Sumary metrics for BulkInsertValues_Error",
	},[]string{"nservice","ntype","nerror"})
)



func init() {
	Metrics = &metrics.Helper{
    	SERVICE_NAME: SERVICE_NAME,
    	DATABASE: DATABASE,
    }
	    prometheus.MustRegister(FindAge_Metrics)
    prometheus.MustRegister(FindAge_Error_Metrics)
    prometheus.MustRegister(UpdateAge_Metrics)
    prometheus.MustRegister(UpdateAge_Error_Metrics)
    prometheus.MustRegister(DeleteById_Metrics)
    prometheus.MustRegister(DeleteById_Error_Metrics)
    prometheus.MustRegister(InsertValues_Metrics)
    prometheus.MustRegister(InsertValues_Error_Metrics)
    prometheus.MustRegister(BulkInsertValues_Metrics)
    prometheus.MustRegister(BulkInsertValues_Error_Metrics)

}

```

#### zerotouch/golang/proto/example_service.proto
```
syntax = "proto3";

package farm.nurture.core.contracts.ExampleService;

option java_multiple_files = true;
option java_package = "farm.nurture.farm.service.proto";
option go_package = "ExampleService/ExampleService";

message RequestHeaders {
    string prefferedUserName = 1;
    string clientId = 2;
    string tracingId = 3;
    bool traceDetails = 4;
    enum LANGUAGE {
      English = 0;
      Hindi = 2;
    }
    LANGUAGE language = 5;

    float latitude = 6;
    float longitude = 7;
    float accuracy = 8;

    enum COUNTRY {
      India = 0;
      Australia = 2;
    }
    COUNTRY country = 9;

    string experimentId = 10;
    repeated Attribs attribs = 11;

    string authToken = 12;
    string appToken = 13;

}

message Attribs {
	string key = 1;
	string value = 2;
}

message Status {
  StatusCode status = 1;
  repeated string  error_messages = 2;
  int32 internal_error_code = 3;
}

enum StatusCode {
  SUCCESS = 0;
  NOT_FOUND = 1;
  ZERO_RESULTS = 2;
  DUPLICATE = 3;
  LIMIT_EXCEEDED = 4;
  INVALID_REQUEST = 5;
  TEMPORARILY_SUSPENDED = 6;
  OVER_USAGE_LIMIT = 7;
  REQUEST_DENIED = 8;
  UNKNOWN_ERROR = 9;
  DB_FAILURE = 10;
}




/* ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 
				FindAge					
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ */ 
message FindAgeRequest {
    RequestHeaders requestHeaders = 1;
    bool isStaleAllowed = 2;

	int32 id = 3;
}
message FindAgeResponseRecord {
	int32 age = 1;
}
message FindAgeResponse {
    Status status = 1;
    int32 count = 2;
    repeated Attribs attribs = 3;
    repeated FindAgeResponseRecord records= 4;
}


/* ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 
				UpdateAge					
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ */ 
message UpdateAgeRequest {
    RequestHeaders requestHeaders = 1;

	int32 age = 2;
	int32 id = 3;
}


message BulkUpdateAgeRequest {
  RequestHeaders requestHeaders = 1;
 repeated UpdateAgeRequest  requests = 2;
}


message UpdateAgeResponse {
    Status status = 1;
    int32 count = 2;
    string recordId = 3;
    repeated Attribs attribs = 4;
    
}


message BulkUpdateAgeResponse {
  Status status = 1; 
 int32 count = 2; 
 repeated UpdateAgeResponse  responses = 3;
}




/* ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 
				DeleteById					
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ */ 
message DeleteByIdRequest {
    RequestHeaders requestHeaders = 1;

	int32 id = 2;
}


message BulkDeleteByIdRequest {
  RequestHeaders requestHeaders = 1;
 repeated DeleteByIdRequest  requests = 2;
}


message DeleteByIdResponse {
    Status status = 1;
    int32 count = 2;
    string recordId = 3;
    repeated Attribs attribs = 4;
    
}


message BulkDeleteByIdResponse {
  Status status = 1; 
 int32 count = 2; 
 repeated DeleteByIdResponse  responses = 3;
}




/* ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 
				InsertValues					
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ */ 
message InsertValuesRequest {
    RequestHeaders requestHeaders = 1;

	int32 id = 2;
	int32 age = 3;
}


message BulkInsertValuesRequest {
  RequestHeaders requestHeaders = 1;
 repeated InsertValuesRequest  requests = 2;
}


message InsertValuesResponse {
    Status status = 1;
    int32 count = 2;
    string recordId = 3;
    repeated Attribs attribs = 4;
    
}


message BulkInsertValuesResponse {
  Status status = 1; 
 int32 count = 2; 
 repeated InsertValuesResponse  responses = 3;
}




/* ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 
				 Multi Queries 					
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ */ 
message MultiRequests {
    bool onTxn = 1;
    repeated Request request = 2;
}

message Request {
    string index = 1;
    oneof ARequest {
        		FindAgeRequest reqFindAge = 2;
		UpdateAgeRequest reqUpdateAge = 3;
		BulkUpdateAgeRequest reqUpdateAgeBulk = 4;
		DeleteByIdRequest reqDeleteById = 5;
		BulkDeleteByIdRequest reqDeleteByIdBulk = 6;
		InsertValuesRequest reqInsertValues = 7;
		BulkInsertValuesRequest reqInsertValuesBulk = 8;

	}
}

message MultiResponses {
    Status status = 1;
    repeated Response response = 2;
}

message Response {
    string index = 1;
    Status status = 2;
    oneof AResponse {
        		FindAgeResponse resFindAge = 3;
		UpdateAgeResponse resUpdateAge = 4;
		BulkUpdateAgeResponse resUpdateAgeBulk = 5;
		DeleteByIdResponse resDeleteById = 6;
		BulkDeleteByIdResponse resDeleteByIdBulk = 7;
		InsertValuesResponse resInsertValues = 8;
		BulkInsertValuesResponse resInsertValuesBulk = 9;

	}
}
service ExampleService {
    
	rpc ExecuteFindAge (FindAgeRequest ) returns (FindAgeResponse) {}
	rpc ExecuteUpdateAge (UpdateAgeRequest ) returns (UpdateAgeResponse) {}
	rpc ExecuteUpdateAgeBulk ( BulkUpdateAgeRequest ) returns ( BulkUpdateAgeResponse ) {}
	rpc ExecuteDeleteById (DeleteByIdRequest ) returns (DeleteByIdResponse) {}
	rpc ExecuteDeleteByIdBulk ( BulkDeleteByIdRequest ) returns ( BulkDeleteByIdResponse ) {}
	rpc ExecuteInsertValues (InsertValuesRequest ) returns (InsertValuesResponse) {}
	rpc ExecuteInsertValuesBulk ( BulkInsertValuesRequest ) returns ( BulkInsertValuesResponse ) {}
	rpc Execute (MultiRequests) returns (MultiResponses) {}
}

```

#### zerotouch/golang/service/service.go
```
package service

import (
	"code.example.com/ExampleService/zerotouch/golang/database/executor"
	"code.example.com/ExampleService/zerotouch/golang/metrics"
	"code.example.com/ExampleService/core/golang/hook"
	fs "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"context"
	"fmt"
	"go.uber.org/zap"
)

var logger *zap.Logger = getLogger()

func getLogger() *zap.Logger {
	logger, err := zap.NewProduction()
	if err != nil {
		panic(fmt.Sprintf("Unable to initialize logger, err: %v", err))
	}
	return logger
}

const (
	
	MULTI_REQUEST = "NF_RG_MULTI_REQUEST"
)

func ExecuteFindAge(ctx context.Context, request *fs.FindAgeRequest) *fs.FindAgeResponse {

	var err error
	defer metrics.Metrics.PushToSummarytMetrics()(metrics.FindAge_Metrics,"FindAge",&err,ctx)
	logger.Info("Serving FindAge request", zap.Any("request", request))

	onRequestResponse := hook.FindAgeExecutor.OnRequest(ctx, request)
    if onRequestResponse != nil {
        response := onRequestResponse
        logger.Info("Skipping ExecuteFindAge request", zap.Any("request", request))
        return response
    }

	response, err := executor.RequestExecutor.ExecuteFindAge(ctx, request)
	if err != nil {
		logger.Error("ExecuteFindAge request failed", zap.Error(err))
		metrics.Metrics.PushToErrorCounterMetrics()(metrics.FindAge_Error_Metrics,err,ctx)
		response = &fs.FindAgeResponse{
             Status: &fs.Status{
				Status: fs.StatusCode_DB_FAILURE,
			},

        }

		onErrorResponse := hook.FindAgeExecutor.OnError(ctx, request, nil, err)
		if onErrorResponse != nil {
            response = onErrorResponse
         }
	    return response
	}

	onDataResponse := hook.FindAgeExecutor.OnData(ctx, request, response)
    if onDataResponse != nil {
        response := onDataResponse
        logger.Info("Returning OnData response for ExecuteeFindAge request", zap.Any("request", request))
        return response
    }

	//On Respponse logic can be added here


	logger.Info("ExecuteFindAge request served successfully!", zap.Any("request", request))
	return response
}

func ExecuteUpdateAge(ctx context.Context, request *fs.UpdateAgeRequest) *fs.UpdateAgeResponse {

	var err error
	defer metrics.Metrics.PushToSummarytMetrics()(metrics.UpdateAge_Metrics,"UpdateAge",&err,ctx)
	logger.Info("Serving UpdateAge request", zap.Any("request", request))

	onRequestResponse := hook.UpdateAgeExecutor.OnRequest(ctx, request)
    if onRequestResponse != nil {
        response := onRequestResponse
        logger.Info("Skipping ExecuteUpdateAge request", zap.Any("request", request))
        return response
    }

    response, err := executor.RequestExecutor.ExecuteUpdateAge(ctx, request)
	if err != nil {
		logger.Error("ExecuteUpdateAge request failed", zap.Error(err))
		metrics.Metrics.PushToErrorCounterMetrics()(metrics.UpdateAge_Error_Metrics,err,ctx)
		response = &fs.UpdateAgeResponse{
             Status: &fs.Status{
				Status: fs.StatusCode_DB_FAILURE,
			},

        }

		onErrorResponse := hook.UpdateAgeExecutor.OnError(ctx, request, nil, err)
		if onErrorResponse != nil {
            response = onErrorResponse
         }
	    return response
	}

	//On Respponse logic can be added here


	logger.Info("ExecuteUpdateAge request served successfully!", zap.Any("request", request))
	return response
}

func ExecuteDeleteById(ctx context.Context, request *fs.DeleteByIdRequest) *fs.DeleteByIdResponse {

	var err error
	defer metrics.Metrics.PushToSummarytMetrics()(metrics.DeleteById_Metrics,"DeleteById",&err,ctx)
	logger.Info("Serving DeleteById request", zap.Any("request", request))

	onRequestResponse := hook.DeleteByIdExecutor.OnRequest(ctx, request)
    if onRequestResponse != nil {
        response := onRequestResponse
        logger.Info("Skipping ExecuteDeleteById request", zap.Any("request", request))
        return response
    }

    response, err := executor.RequestExecutor.ExecuteDeleteById(ctx, request)
	if err != nil {
		logger.Error("ExecuteDeleteById request failed", zap.Error(err))
		metrics.Metrics.PushToErrorCounterMetrics()(metrics.DeleteById_Error_Metrics,err,ctx)
		response = &fs.DeleteByIdResponse{
             Status: &fs.Status{
				Status: fs.StatusCode_DB_FAILURE,
			},

        }

		onErrorResponse := hook.DeleteByIdExecutor.OnError(ctx, request, nil, err)
		if onErrorResponse != nil {
            response = onErrorResponse
         }
	    return response
	}

	//On Respponse logic can be added here


	logger.Info("ExecuteDeleteById request served successfully!", zap.Any("request", request))
	return response
}

func ExecuteInsertValues(ctx context.Context, request *fs.InsertValuesRequest) *fs.InsertValuesResponse {

	var err error
	defer metrics.Metrics.PushToSummarytMetrics()(metrics.InsertValues_Metrics,"InsertValues",&err,ctx)
	logger.Info("Serving InsertValues request", zap.Any("request", request))

	onRequestResponse := hook.InsertValuesExecutor.OnRequest(ctx, request)
    if onRequestResponse != nil {
        response := onRequestResponse
        logger.Info("Skipping ExecuteInsertValues request", zap.Any("request", request))
        return response
    }

    response, err := executor.RequestExecutor.ExecuteInsertValues(ctx, request)
	if err != nil {
		logger.Error("ExecuteInsertValues request failed", zap.Error(err))
		metrics.Metrics.PushToErrorCounterMetrics()(metrics.InsertValues_Error_Metrics,err,ctx)
		response = &fs.InsertValuesResponse{
             Status: &fs.Status{
				Status: fs.StatusCode_DB_FAILURE,
			},

        }

		onErrorResponse := hook.InsertValuesExecutor.OnError(ctx, request, nil, err)
		if onErrorResponse != nil {
            response = onErrorResponse
         }
	    return response
	}

	//On Respponse logic can be added here


	logger.Info("ExecuteInsertValues request served successfully!", zap.Any("request", request))
	return response
}

func ExecuteInsertValuesBulk(ctx context.Context, request *fs.BulkInsertValuesRequest) *fs.BulkInsertValuesResponse {

	var err error
	defer metrics.Metrics.PushToSummarytMetrics()(metrics.BulkInsertValues_Metrics,"InsertValuesBulk",&err,ctx)
	logger.Info("Serving ExecuteInsertValuesBulk request", zap.Any("request", request))

	onRequestResponse := hook.BulkInsertValuesExecutor.OnRequest(ctx, request)
    if onRequestResponse != nil {
        response := onRequestResponse
        logger.Info("Skipping ExecuteInsertValuesBulk request", zap.Any("request", request))
        return response
    }

    response, err := executor.RequestExecutor.ExecuteInsertValuesBulk(ctx, request)
	if err != nil {
		logger.Error("ExecuteInsertValuesBulk request failed", zap.Error(err))
		metrics.Metrics.PushToErrorCounterMetrics()(metrics.InsertValues_Error_Metrics,err,ctx)
		response = &fs.BulkInsertValuesResponse{
			Status: &fs.Status{
				Status: fs.StatusCode_DB_FAILURE,
			},

		}

		onErrorResponse := hook.BulkInsertValuesExecutor.OnError(ctx, request, nil, err)
        if onErrorResponse != nil {
            response = onErrorResponse
        }
        return response
	}

	//On Respponse logic can be added here


	logger.Info("ExecuteInsertValuesBulk request served successfully!", zap.Any("request", request))
	return response
}



func Execute(ctx context.Context, request *fs.MultiRequests) *fs.MultiResponses {

	/*var err error
	defer executor.PushToRequestMetrics()(MULTI_REQUEST,&err,ctx)
	logger.Info("Serving Execute request", zap.Any("request", request))

	response := ExecuteRequestExecutor.onRequest(ctx, request)
	if response != nil {
		err = response.(error)
	}
	if err != nil {
		logger.Error("Execute bad request", zap.Error(err))
		return &fs.MultiResponses{
			Status: &fs.Status{
				Status: fs.StatusCode_INVALID_REQUEST,
			},
		}
	}

	responses := []*fs.Response{}
	errs := executor.Execute(ctx, request)
	for _, err := range errs {
		if err != nil {
			logger.Error("Execute request failed", zap.Error(err))
			response := &fs.Response{
				Status: &fs.Status{
					Status: fs.StatusCode_DB_FAILURE,
				},
			}
			responses = append(responses, response)
		}
	}

	//OnDataLogic can be added here
	//On Respponse logic can be added here

	logger.Info("Execute request served successfully!", zap.Any("request", request))
	return &fs.MultiResponses{
		Status: &fs.Status{
			Status: fs.StatusCode_SUCCESS,
		},
		Response: responses,
	}*/
	return nil
}
```
#### zerotouch/golang/service/service_test.go
```
package service_test

import (
	"code.example.com/ExampleService/core/golang/hook"
	"code.example.com/ExampleService/zerotouch/golang/database/executor"
	"code.example.com/ExampleService/zerotouch/golang/metrics"
	fs "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService"
	"code.example.com/ExampleService/zerotouch/golang/service"
	"context"
	"errors"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/mock"
	"testing"
)

type ExecutorMock struct {
	mock.Mock
}

type MetricsMock struct {
	mock.Mock
}

type HookFindAgeMock struct {
	mock.Mock
}
type HookUpdateAgeMock struct {
	mock.Mock
}
type HookDeleteByIdMock struct {
	mock.Mock
}
type HookInsertValuesMock struct {
	mock.Mock
}
type HookInsertValuesBulkMock struct {
	mock.Mock
}

func (ms *MetricsMock) PushToSummarytMetrics() func(*prometheus.SummaryVec, string, *error, context.Context) {
	return func(request *prometheus.SummaryVec, methodName string, err *error, ctx context.Context) {

		return
	}
}
func (ms *MetricsMock) PushToErrorCounterMetrics() func(*prometheus.CounterVec, error, context.Context) {
	return func(request *prometheus.CounterVec, err error, ctx context.Context) {
		return
	}
}

func (rc *HookFindAgeMock) OnRequest(ctx context.Context, request *fs.FindAgeRequest) *fs.FindAgeResponse {
	var FindAgeResponse *fs.FindAgeResponse
	args := rc.Called(ctx, request)
	mockedFindAgeResponse := args.Get(0)
	if mockedFindAgeResponse != nil {
		FindAgeResponse = mockedFindAgeResponse.(*fs.FindAgeResponse)
	}
	return FindAgeResponse
}

func (rc *HookFindAgeMock) OnResponse(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse {
	var FindAgeResponse *fs.FindAgeResponse
	args := rc.Called(ctx, request, response)
	mockedFindAgeResponse := args.Get(0)
	if mockedFindAgeResponse != nil {
		FindAgeResponse = mockedFindAgeResponse.(*fs.FindAgeResponse)
	}
	return FindAgeResponse
}

func (rc *HookFindAgeMock) OnError(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse, err error) *fs.FindAgeResponse {
	var FindAgeResponse *fs.FindAgeResponse
	args := rc.Called(ctx, request, response, err)
	mockedFindAgeResponse := args.Get(0)
	if mockedFindAgeResponse != nil {
		FindAgeResponse = mockedFindAgeResponse.(*fs.FindAgeResponse)
	}
	return FindAgeResponse
}

func (rc *HookFindAgeMock) OnData(ctx context.Context, request *fs.FindAgeRequest, response *fs.FindAgeResponse) *fs.FindAgeResponse {
	var FindAgeResponse *fs.FindAgeResponse
	args := rc.Called(ctx, request, response)
	mockedFindAgeResponse := args.Get(0)
	if mockedFindAgeResponse != nil {
		FindAgeResponse = mockedFindAgeResponse.(*fs.FindAgeResponse)
	}
	return FindAgeResponse
}
func (rc *HookUpdateAgeMock) OnRequest(ctx context.Context, request *fs.UpdateAgeRequest) *fs.UpdateAgeResponse {
	var UpdateAgeResponse *fs.UpdateAgeResponse
	args := rc.Called(ctx, request)
	mockedUpdateAgeResponse := args.Get(0)
	if mockedUpdateAgeResponse != nil {
		UpdateAgeResponse = mockedUpdateAgeResponse.(*fs.UpdateAgeResponse)
	}
	return UpdateAgeResponse
}

func (rc *HookUpdateAgeMock) OnResponse(ctx context.Context, request *fs.UpdateAgeRequest, response *fs.UpdateAgeResponse) *fs.UpdateAgeResponse {
	var UpdateAgeResponse *fs.UpdateAgeResponse
	args := rc.Called(ctx, request, response)
	mockedUpdateAgeResponse := args.Get(0)
	if mockedUpdateAgeResponse != nil {
		UpdateAgeResponse = mockedUpdateAgeResponse.(*fs.UpdateAgeResponse)
	}
	return UpdateAgeResponse
}

func (rc *HookUpdateAgeMock) OnError(ctx context.Context, request *fs.UpdateAgeRequest, response *fs.UpdateAgeResponse, err error) *fs.UpdateAgeResponse {
	var UpdateAgeResponse *fs.UpdateAgeResponse
	args := rc.Called(ctx, request, response, err)
	mockedUpdateAgeResponse := args.Get(0)
	if mockedUpdateAgeResponse != nil {
		UpdateAgeResponse = mockedUpdateAgeResponse.(*fs.UpdateAgeResponse)
	}
	return UpdateAgeResponse
}
func (rc *HookDeleteByIdMock) OnRequest(ctx context.Context, request *fs.DeleteByIdRequest) *fs.DeleteByIdResponse {
	var DeleteByIdResponse *fs.DeleteByIdResponse
	args := rc.Called(ctx, request)
	mockedDeleteByIdResponse := args.Get(0)
	if mockedDeleteByIdResponse != nil {
		DeleteByIdResponse = mockedDeleteByIdResponse.(*fs.DeleteByIdResponse)
	}
	return DeleteByIdResponse
}

func (rc *HookDeleteByIdMock) OnResponse(ctx context.Context, request *fs.DeleteByIdRequest, response *fs.DeleteByIdResponse) *fs.DeleteByIdResponse {
	var DeleteByIdResponse *fs.DeleteByIdResponse
	args := rc.Called(ctx, request, response)
	mockedDeleteByIdResponse := args.Get(0)
	if mockedDeleteByIdResponse != nil {
		DeleteByIdResponse = mockedDeleteByIdResponse.(*fs.DeleteByIdResponse)
	}
	return DeleteByIdResponse
}

func (rc *HookDeleteByIdMock) OnError(ctx context.Context, request *fs.DeleteByIdRequest, response *fs.DeleteByIdResponse, err error) *fs.DeleteByIdResponse {
	var DeleteByIdResponse *fs.DeleteByIdResponse
	args := rc.Called(ctx, request, response, err)
	mockedDeleteByIdResponse := args.Get(0)
	if mockedDeleteByIdResponse != nil {
		DeleteByIdResponse = mockedDeleteByIdResponse.(*fs.DeleteByIdResponse)
	}
	return DeleteByIdResponse
}
func (rc *HookInsertValuesMock) OnRequest(ctx context.Context, request *fs.InsertValuesRequest) *fs.InsertValuesResponse {
	var InsertValuesResponse *fs.InsertValuesResponse
	args := rc.Called(ctx, request)
	mockedInsertValuesResponse := args.Get(0)
	if mockedInsertValuesResponse != nil {
		InsertValuesResponse = mockedInsertValuesResponse.(*fs.InsertValuesResponse)
	}
	return InsertValuesResponse
}

func (rc *HookInsertValuesMock) OnResponse(ctx context.Context, request *fs.InsertValuesRequest, response *fs.InsertValuesResponse) *fs.InsertValuesResponse {
	var InsertValuesResponse *fs.InsertValuesResponse
	args := rc.Called(ctx, request, response)
	mockedInsertValuesResponse := args.Get(0)
	if mockedInsertValuesResponse != nil {
		InsertValuesResponse = mockedInsertValuesResponse.(*fs.InsertValuesResponse)
	}
	return InsertValuesResponse
}

func (rc *HookInsertValuesMock) OnError(ctx context.Context, request *fs.InsertValuesRequest, response *fs.InsertValuesResponse, err error) *fs.InsertValuesResponse {
	var InsertValuesResponse *fs.InsertValuesResponse
	args := rc.Called(ctx, request, response, err)
	mockedInsertValuesResponse := args.Get(0)
	if mockedInsertValuesResponse != nil {
		InsertValuesResponse = mockedInsertValuesResponse.(*fs.InsertValuesResponse)
	}
	return InsertValuesResponse
}
func (rc *HookInsertValuesBulkMock) OnRequest(ctx context.Context, request *fs.BulkInsertValuesRequest) *fs.BulkInsertValuesResponse {
	var InsertValuesBulkResponse *fs.BulkInsertValuesResponse
	args := rc.Called(ctx, request)
	mockedInsertValuesBulkResponse := args.Get(0)
	if mockedInsertValuesBulkResponse != nil {
		InsertValuesBulkResponse = mockedInsertValuesBulkResponse.(*fs.BulkInsertValuesResponse)
	}
	return InsertValuesBulkResponse
}

func (rc *HookInsertValuesBulkMock) OnResponse(ctx context.Context, request *fs.BulkInsertValuesRequest, response *fs.BulkInsertValuesResponse) *fs.BulkInsertValuesResponse {
	var InsertValuesBulkResponse *fs.BulkInsertValuesResponse
	args := rc.Called(ctx, request, response)
	mockedInsertValuesBulkResponse := args.Get(0)
	if mockedInsertValuesBulkResponse != nil {
		InsertValuesBulkResponse = mockedInsertValuesBulkResponse.(*fs.BulkInsertValuesResponse)
	}
	return InsertValuesBulkResponse
}

func (rc *HookInsertValuesBulkMock) OnError(ctx context.Context, request *fs.BulkInsertValuesRequest, response *fs.BulkInsertValuesResponse, err error) *fs.BulkInsertValuesResponse {
	var InsertValuesBulkResponse *fs.BulkInsertValuesResponse
	args := rc.Called(ctx, request, response, err)
	mockedInsertValuesBulkResponse := args.Get(0)
	if mockedInsertValuesBulkResponse != nil {
		InsertValuesBulkResponse = mockedInsertValuesBulkResponse.(*fs.BulkInsertValuesResponse)
	}
	return InsertValuesBulkResponse
}

func (se *ExecutorMock) ExecuteFindAge(ctx context.Context, request *fs.FindAgeRequest) (*fs.FindAgeResponse, error) {
	var FindAgeResponse *fs.FindAgeResponse
	args := se.Called(ctx, request)
	mockedFindAgeResponse := args.Get(0)
	if mockedFindAgeResponse != nil {
		FindAgeResponse = mockedFindAgeResponse.(*fs.FindAgeResponse)
	}
	return FindAgeResponse, args.Error(1)
}
func (se *ExecutorMock) ExecuteUpdateAge(ctx context.Context, request *fs.UpdateAgeRequest) (*fs.UpdateAgeResponse, error) {
	var UpdateAgeResponse *fs.UpdateAgeResponse
	args := se.Called(ctx, request)
	mockedUpdateAgeResponse := args.Get(0)
	if mockedUpdateAgeResponse != nil {
		UpdateAgeResponse = mockedUpdateAgeResponse.(*fs.UpdateAgeResponse)
	}
	return UpdateAgeResponse, args.Error(1)
}
func (se *ExecutorMock) ExecuteDeleteById(ctx context.Context, request *fs.DeleteByIdRequest) (*fs.DeleteByIdResponse, error) {
	var DeleteByIdResponse *fs.DeleteByIdResponse
	args := se.Called(ctx, request)
	mockedDeleteByIdResponse := args.Get(0)
	if mockedDeleteByIdResponse != nil {
		DeleteByIdResponse = mockedDeleteByIdResponse.(*fs.DeleteByIdResponse)
	}
	return DeleteByIdResponse, args.Error(1)
}
func (se *ExecutorMock) ExecuteInsertValues(ctx context.Context, request *fs.InsertValuesRequest) (*fs.InsertValuesResponse, error) {
	var InsertValuesResponse *fs.InsertValuesResponse
	args := se.Called(ctx, request)
	mockedInsertValuesResponse := args.Get(0)
	if mockedInsertValuesResponse != nil {
		InsertValuesResponse = mockedInsertValuesResponse.(*fs.InsertValuesResponse)
	}
	return InsertValuesResponse, args.Error(1)
}
func (se *ExecutorMock) ExecuteInsertValuesBulk(ctx context.Context, request *fs.BulkInsertValuesRequest) (*fs.BulkInsertValuesResponse, error) {
	var InsertValuesResponse *fs.BulkInsertValuesResponse
	args := se.Called(ctx, request)
	mockedInsertValuesResponse := args.Get(0)
	if mockedInsertValuesResponse != nil {
		InsertValuesResponse = mockedInsertValuesResponse.(*fs.BulkInsertValuesResponse)
	}
	return InsertValuesResponse, args.Error(1)
}

func TestExecuteFindAge(t *testing.T) {
	executorMock := &ExecutorMock{}
	executor.RequestExecutor = &executor.GenericExecutor{
		ServiceExecutor: executorMock,
	}
	metricsMock := &MetricsMock{}
	metrics.Metrics = metricsMock
	hookMock := &HookFindAgeMock{}
	hook.FindAgeExecutor = &hook.GenericFindAgeExecutor{
		FindAgeInterface: hookMock,
	}
	ctx := context.Background()

	Status := &fs.Status{
		Status: fs.StatusCode_SUCCESS,
	}

	mockedResponse := &fs.FindAgeResponse{
		Status: Status,
	}
	request := &fs.FindAgeRequest{}

	metricsMock.On("PushToSummarytMetrics").Return()
	metricsMock.On("IncrementCounterMetrics").Return()
	executorMock.On("ExecuteFindAge", ctx, request).Return(mockedResponse, nil).Once()
	hookMock.On("OnRequest", ctx, request).Return(nil)
	hookMock.On("OnResponse", ctx, request, mockedResponse).Return(nil)
	hookMock.On("OnError", ctx, request, mockedResponse, nil).Return(nil)
	hookMock.On("OnData", ctx, request, mockedResponse).Return(nil)
	response := service.ExecuteFindAge(ctx, request)
	assert := assert.New(t)
	assert.Equal(fs.StatusCode_SUCCESS, response.Status.Status)

	err := errors.New("Some Error")
	mockedResponse.Status = &fs.Status{
		Status: fs.StatusCode_DB_FAILURE,
	}
	executorMock.On("ExecuteFindAge", ctx, request).Return(nil, err).Once()
	hookMock.On("OnError", ctx, request, (*fs.FindAgeResponse)(nil), err).Return(nil)
	response = service.ExecuteFindAge(ctx, request)
	assert.Equal(fs.StatusCode_DB_FAILURE, response.Status.Status)
}

func TestExecuteUpdateAge(t *testing.T) {
	executorMock := &ExecutorMock{}
	executor.RequestExecutor = &executor.GenericExecutor{
		ServiceExecutor: executorMock,
	}
	metricsMock := &MetricsMock{}
	metrics.Metrics = metricsMock
	hookMock := &HookUpdateAgeMock{}
	hook.UpdateAgeExecutor = &hook.GenericUpdateAgeExecutor{
		UpdateAgeInterface: hookMock,
	}
	ctx := context.Background()

	Status := &fs.Status{
		Status: fs.StatusCode_SUCCESS,
	}

	mockedResponse := &fs.UpdateAgeResponse{
		Status: Status,
	}
	request := &fs.UpdateAgeRequest{}

	metricsMock.On("PushToSummarytMetrics").Return()
	metricsMock.On("IncrementCounterMetrics").Return()
	executorMock.On("ExecuteUpdateAge", ctx, request).Return(mockedResponse, nil).Once()
	hookMock.On("OnRequest", ctx, request).Return(nil)
	hookMock.On("OnResponse", ctx, request, mockedResponse).Return(nil)
	hookMock.On("OnError", ctx, request, mockedResponse, nil).Return(nil)

	response := service.ExecuteUpdateAge(ctx, request)
	assert := assert.New(t)
	assert.Equal(fs.StatusCode_SUCCESS, response.Status.Status)

	err := errors.New("Some Error")
	mockedResponse.Status = &fs.Status{
		Status: fs.StatusCode_DB_FAILURE,
	}
	executorMock.On("ExecuteUpdateAge", ctx, request).Return(nil, err).Once()
	hookMock.On("OnError", ctx, request, (*fs.UpdateAgeResponse)(nil), err).Return(nil)
	response = service.ExecuteUpdateAge(ctx, request)
	assert.Equal(fs.StatusCode_DB_FAILURE, response.Status.Status)
}

func TestExecuteDeleteById(t *testing.T) {
	executorMock := &ExecutorMock{}
	executor.RequestExecutor = &executor.GenericExecutor{
		ServiceExecutor: executorMock,
	}
	metricsMock := &MetricsMock{}
	metrics.Metrics = metricsMock
	hookMock := &HookDeleteByIdMock{}
	hook.DeleteByIdExecutor = &hook.GenericDeleteByIdExecutor{
		DeleteByIdInterface: hookMock,
	}
	ctx := context.Background()

	Status := &fs.Status{
		Status: fs.StatusCode_SUCCESS,
	}

	mockedResponse := &fs.DeleteByIdResponse{
		Status: Status,
	}
	request := &fs.DeleteByIdRequest{}

	metricsMock.On("PushToSummarytMetrics").Return()
	metricsMock.On("IncrementCounterMetrics").Return()
	executorMock.On("ExecuteDeleteById", ctx, request).Return(mockedResponse, nil).Once()
	hookMock.On("OnRequest", ctx, request).Return(nil)
	hookMock.On("OnResponse", ctx, request, mockedResponse).Return(nil)
	hookMock.On("OnError", ctx, request, mockedResponse, nil).Return(nil)

	response := service.ExecuteDeleteById(ctx, request)
	assert := assert.New(t)
	assert.Equal(fs.StatusCode_SUCCESS, response.Status.Status)

	err := errors.New("Some Error")
	mockedResponse.Status = &fs.Status{
		Status: fs.StatusCode_DB_FAILURE,
	}
	executorMock.On("ExecuteDeleteById", ctx, request).Return(nil, err).Once()
	hookMock.On("OnError", ctx, request, (*fs.DeleteByIdResponse)(nil), err).Return(nil)
	response = service.ExecuteDeleteById(ctx, request)
	assert.Equal(fs.StatusCode_DB_FAILURE, response.Status.Status)
}

func TestExecuteInsertValuesBulk(t *testing.T) {
	executorMock := &ExecutorMock{}
	executor.RequestExecutor = &executor.GenericExecutor{
		ServiceExecutor: executorMock,
	}
	metricsMock := &MetricsMock{}
	metrics.Metrics = metricsMock
	hookMock := &HookInsertValuesBulkMock{}
	hook.BulkInsertValuesExecutor = &hook.GenericInsertValuesExecutorBulk{
		InsertValuesBulkInterface: hookMock,
	}
	ctx := context.Background()

	Status := &fs.Status{
		Status: fs.StatusCode_SUCCESS,
	}

	mockedResponse := &fs.BulkInsertValuesResponse{
		Status: Status,
	}
	request := &fs.BulkInsertValuesRequest{}

	metricsMock.On("PushToSummarytMetrics").Return()
	metricsMock.On("IncrementCounterMetrics").Return()
	executorMock.On("ExecuteInsertValuesBulk", ctx, request).Return(mockedResponse, nil).Once()
	hookMock.On("OnRequest", ctx, request).Return(nil)
	hookMock.On("OnResponse", ctx, request, mockedResponse).Return(nil)
	hookMock.On("OnError", ctx, request, mockedResponse, nil).Return(nil)

	response := service.ExecuteInsertValuesBulk(ctx, request)
	assert := assert.New(t)
	assert.Equal(fs.StatusCode_SUCCESS, response.Status.Status)

	err := errors.New("Some Error")
	mockedResponse.Status = &fs.Status{
		Status: fs.StatusCode_DB_FAILURE,
	}
	executorMock.On("ExecuteInsertValuesBulk", ctx, request).Return(nil, err).Once()
	hookMock.On("OnError", ctx, request, (*fs.BulkInsertValuesResponse)(nil), err).Return(nil)
	response = service.ExecuteInsertValuesBulk(ctx, request)
	assert.Equal(fs.StatusCode_DB_FAILURE, response.Status.Status)
}

func TestExecuteInsertValues(t *testing.T) {
	executorMock := &ExecutorMock{}
	executor.RequestExecutor = &executor.GenericExecutor{
		ServiceExecutor: executorMock,
	}
	metricsMock := &MetricsMock{}
	metrics.Metrics = metricsMock
	hookMock := &HookInsertValuesMock{}
	hook.InsertValuesExecutor = &hook.GenericInsertValuesExecutor{
		InsertValuesInterface: hookMock,
	}
	ctx := context.Background()

	Status := &fs.Status{
		Status: fs.StatusCode_SUCCESS,
	}

	mockedResponse := &fs.InsertValuesResponse{
		Status: Status,
	}
	request := &fs.InsertValuesRequest{}

	metricsMock.On("PushToSummarytMetrics").Return()
	metricsMock.On("IncrementCounterMetrics").Return()
	executorMock.On("ExecuteInsertValues", ctx, request).Return(mockedResponse, nil).Once()
	hookMock.On("OnRequest", ctx, request).Return(nil)
	hookMock.On("OnResponse", ctx, request, mockedResponse).Return(nil)
	hookMock.On("OnError", ctx, request, mockedResponse, nil).Return(nil)

	response := service.ExecuteInsertValues(ctx, request)
	assert := assert.New(t)
	assert.Equal(fs.StatusCode_SUCCESS, response.Status.Status)

	err := errors.New("Some Error")
	mockedResponse.Status = &fs.Status{
		Status: fs.StatusCode_DB_FAILURE,
	}
	executorMock.On("ExecuteInsertValues", ctx, request).Return(nil, err).Once()
	hookMock.On("OnError", ctx, request, (*fs.InsertValuesResponse)(nil), err).Return(nil)
	response = service.ExecuteInsertValues(ctx, request)
	assert.Equal(fs.StatusCode_DB_FAILURE, response.Status.Status)
}
```
#### zerotouch/golang/setup/server.go
```
package setup

import (
	fs "code.exmple.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"code.example.com/ExampleService/zerotouch/golang/service"
	"context"
)

type sExampleService struct {
	fs.UnimplementedExampleServiceServer
	
	
}

var ExampleService *sExampleService = &sExampleService{
    
}



func (fs *sExampleService) ExecuteFindAge(ctx context.Context, request *fs.FindAgeRequest) (*fs.FindAgeResponse, error) {

	return service.ExecuteFindAge(ctx, request), nil
}

func (fs *sExampleService) ExecuteUpdateAge(ctx context.Context, request *fs.UpdateAgeRequest) (*fs.UpdateAgeResponse, error) {

	return service.ExecuteUpdateAge(ctx, request), nil
}

func (fs *sExampleService) ExecuteDeleteById(ctx context.Context, request *fs.DeleteByIdRequest) (*fs.DeleteByIdResponse, error) {

	return service.ExecuteDeleteById(ctx, request), nil
}

func (fs *sExampleService) ExecuteInsertValues(ctx context.Context, request *fs.InsertValuesRequest) (*fs.InsertValuesResponse, error) {

	return service.ExecuteInsertValues(ctx, request), nil
}

func (fs *sExampleService) ExecuteInsertValuesBulk(ctx context.Context, request *fs.BulkInsertValuesRequest) (*fs.BulkInsertValuesResponse, error) {

	return service.ExecuteInsertValuesBulk(ctx, request), nil
}



func (fs *sExampleService) Execute(ctx context.Context, request *fs.MultiRequests) (*fs.MultiResponses, error) {

    // TO-DO
	return nil, nil
}

```
#### zerotouch/golang/main.go
```
package main

import (
	proto "code.example.com/ExampleService/zerotouch/golang/proto/ExampleService/ExampleService"
	"code.example.com/ExampleService/zerotouch/golang/setup"
	"code.example.com/ExampleService/core/golang/hook"
	"flag"
	"fmt"
	grpcPrometheus "github.com/grpc-ecosystem/go-grpc-prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
	"go.uber.org/zap"
	"google.golang.org/grpc"
	"net"
	"net/http"
	
)

func runMonitoring(grpcServer *grpc.Server) {
	// register prometheus
	grpcPrometheus.Register(grpcServer)
	http.Handle("/metrics", promhttp.Handler())
	err := http.ListenAndServe(fmt.Sprintf("%s:%d", "0.0.0.0", 6005), nil)
	if err != nil {
		logger.Panic("Unable to start prometheus handler", zap.Error(err))
	}
}



func main() {

	port := flag.Int("port", 6000, "Port for GRPC server to listen")
	flag.Parse()
	logger.Info("Starting Farm Service Service!")
	lis, err := net.Listen("tcp", fmt.Sprintf("0.0.0.0:%d", *port))
	if err != nil {
		logger.Fatal("Unable to listen on port", zap.Int("port", *port), zap.Error(err))
	}

	grpcServer := grpc.NewServer(
		grpc.StreamInterceptor(grpcPrometheus.StreamServerInterceptor),
		grpc.UnaryInterceptor(grpcPrometheus.UnaryServerInterceptor))
	proto.RegisterExampleServiceServer(grpcServer, setup.ExampleService)
	logger.Info("Registered server",
		zap.Any("grpcServer", grpcServer), zap.Any("listener", lis), zap.Int("port", *port))

	// on GRPC services
	go runMonitoring(grpcServer)

	

	hook.PreStartUpHook()

	// Start server
	err = grpcServer.Serve(lis)
	if err != nil {
		logger.Fatal("Unable to listen on service", zap.Int("port", *port), zap.Error(err))
	}

	hook.PostStartUpHook()
}

```

### run_local.sh
```shell
#!/bin/bash

go mod tidy
go mod vendor
go fmt
echo "Downloaded dependencies for go modules"

CONFIG_DIR="${CONFIG_DIR:-$PWD/config}"
echo "CONFIG_DIR = $CONFIG_DIR, config is read from this directory if you want to modify this path pass variable and run it again, CONFIG_DIR=<...> ./run_local.sh"
echo "We read db_config.json(db connection params), other files from $CONFIG_DIR, make sure you have right values in it"

echo "Building the code"
cd zerotouch/golang/ || exit
go build -o main . || exit

echo "Build successful! Starting on port 5000, make sure this port is not already used by another process"
echo "**************************** Application log from here onwards **************************"
DB_USERNAME=root DB_PASSWORD=MySQLroot CONFIG_DIR=$CONFIG_DIR ./main
```

### build.sh
```shell
#!/bin/bash

go get code.nurture.farm/Core/Contracts
go mod tidy
go mod vendor

# Build docker image
docker build -t example-service-image .
```
### build_and_publish.sh
```shell
#!/bin/bash

sh build.sh $1
build_out=$(docker images --filter=reference="example-service-image:$1" | grep "example-service-image")
if [[ -z "$build_out" ]]
then
  echo "Exiting since build failed"
  exit 1
fi

parsed_tag="example-service-image:$1"
echo "Parsed tag is $parsed_tag"

aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin ECR_LINK
docker tag "$parsed_tag" DOCKER_IMAGE_TAG:$1
docker push DOCKER_IMAGE_TAG:$1
```

### Docker.file
```
FROM golang:1.14.2-alpine3.11

RUN apk update && apk --no-cache add ca-certificates

RUN apk update && apk add tzdata
RUN cp /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
RUN echo "Asia/Kolkata" > /etc/timezone

RUN apk update && apk add git
RUN mkdir -p /example_service/
ADD . /example_service/

ENV SERVICE=example_service
ENV NAMESPACE=
ENV CONFIG_DIR=/example_service/core/golang/config
ENV ENV=dev
WORKDIR /example_service/zerotouch/golang

RUN go build -o main .

EXPOSE 6000
EXPOSE 6005
CMD ["/example_service/zerotouch/golang/main"]

```



