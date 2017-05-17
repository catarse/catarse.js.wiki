Welcome to the catarse.js wiki!


Using Yaml:
 

    import _ from 'underscore';
    import I18n from 'i18n-js';
    import h from '../h';

    const I18nScope = _.partial(h.i18nScope, 'menu');

    I18n.t('history.your_items', I18nScope())

