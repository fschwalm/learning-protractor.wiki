# Explorando o arquivo conf.js

### Configuração básica:
   
    exports.config = {
        directConnect: true,
        specs: ['your-spec.js']
    }; 

_Configuração básica do protractor, irá conectar diretamente no browser, chrome por default, e rodará o teste sem precisar do webdriver startado._

Essa opção também funciona para o firefox, basta você dizer especificar o browser:

    exports.config = {
        capabilities: {
             'browserName': 'firefox'
        },
        directConnect: true,
        specs: ['your-spec.js']
    };  

### Usando múltiplos browsers:

    exports.config = {
        multiCapabilities: [{
           'browserName': 'firefox'
        }, {
           'browserName': 'chrome'
        }],     
        directConnect: true,
        specs: ['your-spec.js']
    };  

_Protractor will run tests in parallel against each set of capabilities. Please note that if `multiCapabilities` is defined, the runner will ignore the `capabilities` configuration._
