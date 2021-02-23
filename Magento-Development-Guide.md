https://learnku.com/docs/laravel/5.5

**HTTP 请求**

`class Test extends \Magento\Framework\App\Action\Action
{
    public function execute()
    {
        $this->getRequest()->isPost() || !$this->formKeyValidator->validate($this->getRequest()
    }
}`
