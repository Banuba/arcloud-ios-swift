platform :ios, '15.0'

source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/sdk-banuba/banuba-sdk-podspecs.git'
source 'https://github.com/Banuba/specs.git'

target 'arcloud-ios-swift' do
  use_frameworks!

  pod 'BanubaSdk', '> 1'
  pod 'BanubaARCloudSDK', '1.48.2'

  target 'arcloud-ios-swiftUITests' do
    inherit! :search_paths
  end
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      minimum = config.build_settings.fetch('IPHONEOS_DEPLOYMENT_TARGET', '0')
      if Gem::Version.new(minimum) < Gem::Version.new('15.0')
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
