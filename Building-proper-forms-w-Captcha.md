Most usage-level issues stem from building forms improperly.  Make sure that you're using properly wired factories that are connected to the FormElementManager to get your forms, and not just instantiating them directly.

Here's an example.  First, build your Form and your InputFilter; basic skeletons below:

## Form Objects

### Registration Form

    <?php
    
    namespace LDP\Form;
    
    use CirclicalRecaptcha\Form\Element\Recaptcha;
    
    use Zend\Form\Element\Text;
    use Zend\Form\Form;
    
    class RegistrationForm extends Form
    {
        private $locale;
    
        public function __construct(string $name, string $locale)
        {
            parent::__construct($name);
            $this->setAttribute('novalidate', '');
    
            $this->locale = $locale;
        }
    
        public function init()
        {
            $this->add([
                'name' => 'first_name',
                'type' => Text::class,
                'options' => [
                    'label' => _('First Name'),
                ],
                'attributes' => [
                    'class' => 'form-control',
                ],
            ]);
    
            $this->add([
                'name' => 'g-recaptcha-response',
                'type' => Recaptcha::class,
                'options' => [
                    'label' => _('Please complete the challenge below'),
                    'hl' => $this->locale,
                ],
            ]);
        }
    }

### InputFilter

    <?php
    
    namespace LDP\InputFilter;
    
    use Zend\InputFilter\InputFilter;
    
    class RegistrationInputFilter extends InputFilter
    {
        const RECAPTCHA = 'g-recaptcha-response';
    
        public function __construct()
        {
            // do your thing
        }
    
        public function init()
        {
            $this->add([
                'name' => self::RECAPTCHA,
                'required' => true,
                'messages' => [_("Please complete the anti-robot check!")],
                'validators' => [
                    ['name' => \CirclicalRecaptcha\Form\Validator\RecaptchaValidator::class,],
                ],
            ]);
    
            $this->get(self::RECAPTCHA)->setBreakOnFailure(true);
        }
    }


## Factory Objects

### Form Factory

Here are the guts of your factory. They're usually a bit more decorated with objects and hydrators and such, but this is enough to evidence construction:

    use LDP\Form\RegistrationForm;
    use LDP\InputFilter\RegistrationInputFilter;
    use Zend\ServiceManager\FactoryInterface;
    use Zend\ServiceManager\ServiceLocatorInterface;

    class RegistrationFormFactory implements FactoryInterface
    {
        /**
         * {@inheritdoc}
         */
        public function createService(ServiceLocatorInterface $serviceLocator)
        {
            // bad code, don't do this -- but this is just to show the difference between ZF2 and ZF3
            $sm = $serviceLocator; // ZF3, no confusion
            // $sm = $serviceLocator->getServiceLocator();  ZF2, you need to get the locator, from the form manager
    
            $locale = 'en_US';
            $form = new RegistrationForm('registration', $locale);
            $form->setInputFilter(
                $sm->get('InputFilterManager')->get(RegistrationInputFilter::class)
            );
    
            return $form;
        }
    }

### InputFilter Factory

Here's a basic skeleton to get your factory together:

    use LDP\InputFilter\RegistrationInputFilter;
    use Zend\ServiceManager\FactoryInterface;
    use Zend\ServiceManager\ServiceLocatorInterface;
    
    class RegistrationInputFilterFactory implements FactoryInterface
    {
        public function createService( ServiceLocatorInterface $serviceLocator )
        {
            return new RegistrationInputFilter();
        }
    }


# Tying it all together

Don't just:

    new FooForm();

That won't work, because your form isn't being put through its instantiation cycle. First, wire the new Form and InputFilter with proper service manager declarations, e.g. (with proper use statements):

    'form_elements' => [
        'factories' => [
            RegistrationForm::class => RegistrationFormFactory::class,
        ],
    ],

    'input_filters' => [
        'factories' => [
            RegistrationInputFilter::class => RegistrationInputFilterFactory::class,
        ],
    ],

Lastly, where you typically use Forms in controllers, inject the form into your controller using DI.

    new FooController($container->get(RegistrationForm::class));

Hopefully this is enough to get you going!

