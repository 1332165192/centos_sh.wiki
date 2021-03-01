```
/**
*使用ThreadLocal控制执行次数
*/
class TuitionApplicationTests {

    static CountDownLatch countDownLatch = new CountDownLatch(1);


    static ThreadLocal<Integer> threadLocal = new ThreadLocal<Integer>();


    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            new Thread(() -> {
                try {
                    countDownLatch.await();
                    new TuitionApplicationTests().testMethod();
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }).start();
        }
        countDownLatch.countDown();
    }

    public String testMethod() {
        try {
            Integer integer = threadLocal.get();
            threadLocal.set(integer == null ? 1 : ++integer);
            System.out.println("--ThreadName:" + Thread.currentThread().getName() + "--threadLocal i:" + threadLocal.get());
            if (true) {
                throw new RuntimeException("重试");
            }
            threadLocal.remove();
        } catch (RuntimeException r) {
            if (threadLocal.get() > 3) {
                System.out.println("重试3次了。。。count:" + threadLocal.get());
                threadLocal.remove();
                return null;
            }
            return testMethod();
        }
        return null;
    }
}
```
