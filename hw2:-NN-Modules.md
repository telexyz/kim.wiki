## [Tips to pass hw2](https://forum.dlsyscourse.org/t/some-tips-i-found-helpful/2473)

[BatchNorm and LayerNorm, SGD and Adam](https://forum.dlsyscourse.org/t/q3-numerical-issue-in-sgd-and-adam/2279/17)
<img width="775" alt="Screen Shot 2022-11-01 at 20 00 43" src="https://user-images.githubusercontent.com/8133/199238424-2d9ef677-fe5f-458f-836b-d626486dbee9.png">

[test_mlp_eval_epoch_1](https://forum.dlsyscourse.org/t/q5-how-were-the-average-error-rate-and-the-average-loss-over-all-samples-computed/2295/7)
<img width="784" alt="Screen Shot 2022-11-01 at 20 12 57" src="https://user-images.githubusercontent.com/8133/199241514-90d675b4-915c-42e9-b639-555613480f7d.png">

[test_mlp_train_mnist_1](https://forum.dlsyscourse.org/t/can-some-one-share-pseudo-code-about-train-mnist/2388/5)
<img width="854" alt="Screen Shot 2022-11-01 at 20 14 35" src="https://user-images.githubusercontent.com/8133/199241640-5e07f7c3-4701-4118-8ab7-751e43bc2f37.png">

- - -

## Cần làm rõ

https://forum.dlsyscourse.org/t/calling-detach-to-reduce-tensor-count-causes-hw1-test-compute-gradient-fail/2469

Calling detach() in backward will fail test gradient_of_gradient. I don't think it's important, since we never do gradient_of_gradient in optimization.

<img width="1102" alt="Screen Shot 2022-10-31 at 22 15 40" src="https://user-images.githubusercontent.com/8133/199241702-0d49cc16-19ff-42c1-8fc2-601f71d81520.png">

Don't know why tensor count of the test case is exactly 1132?
<img width="816" alt="Screen Shot 2022-10-31 at 22 24 37" src="https://user-images.githubusercontent.com/8133/199241733-4299ed4a-d62b-4599-8ddc-d8f1017fcede.png">

<img width="789" alt="Screen Shot 2022-11-02 at 04 54 14" src="https://user-images.githubusercontent.com/8133/199349378-f7d6d50d-b46b-4d77-aacf-e3fc6bf57c42.png">
