# Jest docs
## Jest 的断言
```javascript
toBe() // 可以判断两个对象是否相等
not.toBe() // 不等
toBeNull() //判断是否为空
toBeUndefined() // undefined
toBeDefined()
toBeTruthy() // true
toBeFalsy // false
toBeGreaterThan(3) // 大于 3
toBeGreaterThanOrEqual(3) //大于或等于 3
toBeLessThan(3) // 小于 3
toBeLessThanOrEqual(3)
toBeCloseTo(0.3) // 判断浮点数
toMatch() // 正则
toContain()
toThrow() // 异常 
```
## Jest mock
类似 `sinon.spy()`
```javascript
function forEach(items, callback) {
  for (let index = 0; index < items.length; index ++) {
    callback(items[index]);
  }
}
const cbMock = jest.fn();
forEach([0, 1], cbMock);

// 判断是否执行两次
expect(cbMock.mock.calls.length).toBe(2);

// 判断函数首次执行的第一个形参为 0
expect(cbMock.mock.calls[0][0]).toBe(0);
// 判断函数第二次次执行的第一个形参为 1
expect(cbMock.mock.calls[1][0]).toBe(0);
```