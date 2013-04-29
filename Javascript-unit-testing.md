There are some differents tools or frameworks for implementing unit testing on client side.

We will see the two options most frequently used:
* Jasmine: [pivotal.github.io/jasmine/](http://pivotal.github.io/jasmine/)
* Mocha: [visionmedia.github.io/mocha/](http://visionmedia.github.io/mocha/)

First, switching between both options is relatively easy. The basic **describe** and **it** BDD pattern is identical. You will need to change how you do your assertions and switch to a different interface for asynchronous tests. 

## Jasmine
It is easier to get started, it’s all-in-one package will generally get you and a team up and testing much faster.

### Synchronous code
Jasmine aims to be easy to read. A simple _hello world_ test looks like this
``` Javascript
describe('Hello world', function() {
	it('says hello', function() {
		expect(helloWorld()).toEqual("Hello world!");
	});
});
```

### Asynchronous code
Jasmine also has support for running specs that require testing asynchronous operations.
```
describe("Asynchronous specs", function() {
	var value, flag;
	it("should support async execution of test preparation and exepectations", function() {
		runs(function() {
			flag = false;
			value = 0;
			setTimeout(function() { flag = true; }, 500);
		});
		waitsFor(function() {
			value++;
			return flag;
		}, "The Value should be incremented", 750);
		runs(function() {
			expect(value).toBeGreaterThan(0);
		});
	});
});
```

## Mocha
It is significantly more flexible, but you have to piece it together yourself.
This flexibility is great because you can build the test environment that you really want. But it means you have more work to do, more individual pieces to maintain / keep up to date, etc.

Mocha's asynchronous interface is much simpler and more consistent. Tests and setup can be either synchronous or asynchronous.

### Synchronous code
When testing synchronous code, omit the callback and Mocha will automatically continue on to the next test

```
describe('Array', function(){
  describe('#indexOf()', function(){
    it('should return -1 when the value is not present', function(){
      [1,2,3].indexOf(5).should.equal(-1);
      [1,2,3].indexOf(0).should.equal(-1);
    })
  })
})
```

### Asynchronous code
Testing asynchronous code with Mocha could not be simpler! Simply invoke the callback when your test is complete. By adding a callback (usually named _done_) to _it()_ Mocha will know that it should wait for completion.
```
describe('User', function(){
  describe('#save()', function(){
    it('should save without error', function(done){
      var user = new User('Luna');
      user.save(function(err){
        if (err) throw err;
        done();
      });
    })
  })
})
```

# Conclusion
While Mocha would seem to be a more complete and more flexible option, Jasmine is a very good tool too. Mocha is more flexible but more complex too. Jasmine satisfies all needs. 

The first approach of unit test in Host Tools Web Client Project was written in Jasmine, using the asynchronous mode.