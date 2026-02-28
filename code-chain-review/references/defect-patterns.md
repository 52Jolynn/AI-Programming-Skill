# 代码审查缺陷模式

## 常见参数传递缺陷

### 模式1：参数缺失
```go
// 设计：func ProcessUser(id int, name string, age int)
// 实际：func ProcessUser(id int, name string)
```
**检测方法**：将函数签名与设计文档对比
**风险**：运行时错误，处理不正确

### 模式2：类型不匹配
```go
// 设计：id string
// 实际：id int
```
**检测方法**：对照设计检查类型声明
**风险**：数据截断，运行时异常

### 模式3：参数顺序错误
```go
// 设计：func CreateUser(name string, age int)
// 实际：func CreateUser(age int, name string)
```
**检测方法**：验证参数顺序一致性
**风险**：值交换，数据不正确

## 常见字段映射缺陷

### 模式1：JSON标签不匹配
```go
// 设计：{"user_name": "John"}
// 代码：json:"userName"
```
**检测方法**：将JSON标签与API规范对比
**风险**：违反API契约

### 模式2：响应字段缺失
```go
// 设计响应：{id, name, email, created_at}
// 实际响应：{id, name}
```
**检测方法**：将响应结构与规范对比
**风险**：客户端损坏，数据不完整

### 模式3：类型转换丢失
```go
// 数据库：BIGINT
// 代码：int32
```
**检测方法**：检查类型大小是否匹配
**风险**：数据溢出，静默截断

## 缺失实现缺陷

### 模式1：TODO无实现
```go
func ValidateInput(input string) bool {
    // TODO: Implement validation
    return true
}
```
**检测方法**：搜索TODO、FIXME注释
**风险**：安全漏洞，缺陷

### 模式2：存根函数
```go
func ProcessPayment(amount float64) error {
    log.Println("Payment processing not implemented")
    return nil
}
```
**检测方法**：检查只有日志无实际动作
**风险**：静默失败

### 模式3：不完整的错误处理
```go
func GetUser(id int) (*User, error) {
    user, err := db.GetUser(id)
    if err != nil {
        return nil, nil  // Lost error information
    }
    return user, nil
}
```
**检测方法**：检查错误传播模式
**风险**：丢失错误上下文，调试困难

## 冗余代码缺陷

### 模式1：重复函数
```go
func CalculateTotal(items []Item) float64 {
    // 实现A
}

func CalculateOrderTotal(items []Item) float64 {
    // 相同的实现A
}
```
**检测方法**：搜索相似的函数实现
**风险**：维护负担，不一致

### 模式2：死代码
```go
func UnusedFunction() {
    // 从未被调用
}
```
**检测方法**：搜索未被调用的函数
**风险**：代码膨胀，混淆

### 模式3：未使用的导入
```go
import (
    "fmt"  // 从未使用
    "os"
)
```
**检测方法**：检查导入使用情况
**风险**：编译时间增加，混淆

## 设计模式缺陷

### 模式1：分层违规
```go
// Repository直接调用外部API
func (r *UserRepository) CreateUser(user *User) error {
    response, http.Post(...)  // 违规：Repository不应发起HTTP调用
}
```
**检测方法**：验证分层边界
**风险**：架构侵蚀

### 模式2：YAGNI违规
```go
// 为单一用例设计的复杂抽象
type UserProcessorFactorySingletonImpl interface {
    CreateProcessor() Processor
    Initialize() error
    Configure(config Config) error
    Validate() error
}

// 仅使用一次
func (u *UserProcessorFactorySingletonImpl) CreateProcessor() Processor {
    return &BasicProcessor{}
}
```
**检测方法**：检查抽象复杂度与使用率对比
**风险**：过度工程化，维护负担

### 模式3：错误的设计模式
```go
// 使用全局变量进行依赖注入
var db *Database

func SetDB(database *Database) {
    db = database
}

func GetUser(id int) (*User, error) {
    return db.Query(...)  // 应使用正确的DI
}
```
**检测方法**：验证模式使用是否符合设计
**风险**：可测试性问题，隐藏依赖

## 历史修复模式

### 模式1：空指针修复
**常见修复**：解引用前添加空值检查
```go
if user == nil {
    return nil, ErrUserNotFound
}
```

### 模式2：错误传播修复
**常见修复**：用上下文包装错误
```go
return nil, fmt.Errorf("failed to get user %d: %w", id, err)
```

### 模式3：竞态条件修复
**常见修复**：添加互斥锁或使用原子操作
```go
mu.Lock()
defer mu.Unlock()
counter++
```

### 模式4：资源泄漏修复
**常见修复**：确保正确清理
```go
defer file.Close()
defer rows.Close()
```
