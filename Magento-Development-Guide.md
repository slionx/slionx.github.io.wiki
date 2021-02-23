https://learnku.com/docs/laravel/5.5

**HTTP 请求**

`
use Magento\Framework\App\Config\ScopeConfigInterface;

class Test extends \Magento\Framework\App\Action\Action
{
    public function execute()
    {
$getEmail = $this->getRequest()->getParam('email');
        $this->getRequest()->isPost() || !$this->formKeyValidator->validate($this->getRequest();
$storeManager = $this->_objectManager->get('\Magento\Store\Model\StoreManagerInterface');
    }
private function getCookieMetadataFactory()
    {
        if (!$this->cookieMetadataFactory) {
            $this->cookieMetadataFactory = \Magento\Framework\App\ObjectManager::getInstance()->get(
                \Magento\Framework\Stdlib\Cookie\CookieMetadataFactory::class
            );
        }
        return $this->cookieMetadataFactory;
    }
}`
